---
title: The cache
description: Where otok keeps downloads and builds, how to clean it, and how a team shares its builds.
sidebar:
  order: 5
---

Everything otok downloads and builds is kept in one cache, shared by every project of the machine:

| System | Default location |
|---|---|
| macOS | `~/Library/Caches/otok` |
| Linux | `$XDG_CACHE_HOME/otok`, or `~/.cache/otok` |
| Windows | `%LOCALAPPDATA%\otok\cache` |

`cache-dir` in [`config.toml`](/reference/config/) or `OTOK_CACHE_DIR` puts it elsewhere.

Every entry is found by the hash of everything that made it: a download by its sha256, a build by the recipe, the
source, the options, the flags, the toolchain and the builds of its dependencies. Two projects asking for the same
library with the same options share one build. Nothing in the cache is an input of its own, so it can be deleted at
any time: otok fetches and builds again what is missing. It is marked with a `CACHEDIR.TAG`, which backup tools skip.

## Cleaning

Entries not used for 30 days are removed automatically, at most once a day, by a later `otok install`.
`cache-max-age` in `config.toml` changes the number of days; `0` turns it off.

```sh
otok clean --unused              # entries unused for cache-max-age days, now
otok clean --unused --days 7
otok clean --builds              # built libraries, dev builds and the logs of failed builds
otok clean --downloads
otok clean --sources             # unpacked sources and git repositories
otok clean                       # everything
otok clean --dry-run             # what would be removed
```

## Sharing builds between machines

A team can share what its machines build through a store of its own, so that CI and every developer do not build the
same libraries again. There is no public store: built libraries reach only the machines you give them to. A store is
a directory (a network share) or an HTTP server: nginx with WebDAV, [bazel-remote](https://github.com/buchgr/bazel-remote),
a generic repository of Artifactory, anything that answers `GET` and `PUT` of files.

Stores are named in the [`config.toml`](/reference/config/) of each machine, never in a project, so cloning a project
never makes otok take binaries from a place you did not choose:

```toml
# a developer's machine: takes what is there
[[build-cache]]
url = "https://otok-cache.example.com/team"
token-file = "~/.config/example/otok-cache-read-token"

# CI: puts there what it builds
[[build-cache]]
url = "https://otok-cache.example.com/team"
push = true
token-file = "~/.config/example/otok-cache-write-token"
```

`otok install` looks for each library in the local cache first, then in the stores in their order, and builds only
what none has; it fetches the sources of those alone. A library found in a store is checked (its hash, the key it was
built for, its binaries) before it enters the local cache. A request to a store that fails is a warning, and the library
is built (or not pushed); after three failures in a row, reads and pushes counted apart, the store is left alone for the
rest of the command (otok 0.7.21 and later; earlier, after the first). What a command has found in a store or pushed to it
is not asked for or sent again. `otok install --no-build-cache` uses the local cache alone.

```sh
otok cache status                # where each library would come from: the local cache, a store, a build
otok cache push                  # put what the local cache holds (builds, sources) into the stores that take pushes
otok cache push zlib --store URL # the builds of one library, into one store
```

Libraries built from a source or recipe of a path on your machine (a `path` of `otok.toml`) are not pushed unless the
store has `push-local = true`; those of [dev builds](/guides/dev-builds/) never are.

### Sources in the store

A store keeps the sources of the libraries too (otok 0.7.13 and later): the archives of sources and resources, and the
commits of git repositories (sources, resources, recipes and their submodules). A machine that has to build a library
asks the stores for its sources before it downloads them from upstream, so a large source travels from its upstream
once for the whole team, not once per machine and per CI run.

- A store is tried after your [mirrors and rewritten URLs](/guides/fetch/) and before the locations the recipe names.
- What comes from a store is checked against the sha256 or the commit of the recipe, as every download is: a store
  cannot change what is built, and a file that does not match is a warning, after which otok tries the next location.
- A store with `push = true` receives every source this machine downloaded from elsewhere, in the background while it
  builds. Sources of files and repositories on your machine are pushed only with `push-local = true`.
- A git commit is kept as git's own pack of that commit alone, its files without history, about the size of a
  `.tar.gz` of them; otok hands it to git, which checks every file.
- `sources = false` keeps a store to built libraries alone:

```toml
[[build-cache]]
url = "https://otok-cache.example.com/team"
push = true
sources = false
```

[`otok publish`](/recipes/publish/)
takes the dependencies of the recipes it publishes from the stores and pushes what it builds, but builds those recipes
on the machine, from sources fetched from their own locations: a publication says that those locations serve them.
`publish-sources = true` on a store lets it take their sources from that store too (otok 0.7.13 and later), for a team
whose store is filled from those locations, such as by its own publishing machine; `otok publish
--sources-from-build-cache` does the same for every store, for one run.

When the recipes it publishes were built or fetched on the machine before, by `otok publish --dry-run --working-tree`
(a recipe of a path, not pushed) or `otok bump` (which downloads the new sources without the stores), `otok publish`
finds them in its local cache and builds nothing: it still pushes those builds and their sources to the stores that
lack them (otok 0.7.14 and later). The dependencies it finds in the local cache are left to `otok cache push`.

### Large files in parts

Some servers and proxies refuse a request above a size: Cloudflare, in front of a store reached from the internet,
refuses bodies above 100 MB on its free plan. `part-size` on a store cuts what is pushed larger than that into parts
(otok 0.7.15 and later):

```toml
[[build-cache]]
url = "https://otok-cache.example.com/team"
push = true
part-size = "64M"   # bytes, or K, M, G; 0 or none cuts nothing
```

Nothing is cut unless a machine says so, and reading needs no setting: otok joins the parts and checks the whole as it
checks any file of a store. In CI, `OTOK_BUILD_CACHE_PART_SIZE` gives the stores of the variables a part size. An otok
older than 0.7.15 does not read builds cut into parts: it builds them, with a warning.

A library is found in a store only when everything that went into its build is the same, the toolchain included: pin
the versions of Xcode, Visual Studio, the NDK and the compilers on the machines that share a store. Whoever reads a
store trusts everyone who may write to it: give the write token to CI and to the people who build releases, a read
token to the others.

otok removes nothing from a store; prune it on the server, by the access time of its files (`ac/` holds a small file
per build or git commit, `cas/` the archives they name and the source archives). The layout and the protocol are in the
[specification](https://github.com/otok-dev/otok/blob/main/docs/formats/cache.md#12-shared-build-cache).

## Logs

`otok log <library>` shows the log of the latest build of a library kept in the cache, a failed one too;
`otok log <library> --list` lists them.
