---
title: Publish a recipe
description: Put a recipe into the public index, so that projects can use it by its id.
sidebar:
  order: 3
---

Published, a recipe is used as `recipe = "you/cjson"` with a version constraint, shows on the
[catalog](https://otok-dev.github.io/index/), and is updated by `otok update`. Publishing adds an *entry* to the
[index](https://github.com/otok-dev/index): the recipe's description, options and dependencies, and where its tree is
(a git repository, a commit, a directory) with the hash of its files. The recipe itself stays in your repository,
under your license.

## Before you publish

1. **Put the recipe into a git repository** that others can fetch over HTTPS, such as a public repository on GitHub.
   One repository may hold many recipes, each in a directory of its own (`recipes/<library>/<line>/<variant>/` is the
   layout of [otok-dev/recipes](https://github.com/otok-dev/recipes)). Commit and push it: an entry names the commit.
2. **Make it complete.** Publishing checks more than a build from a directory:
   - every toolchain has a `default-recipe` in the index;
   - on macOS and Linux, the build runs no program of the build environment (Xcode's python3 or bison) that the
     recipe does not declare: declare it, or give it as `false` when the build only looks for it
     ([Programs a build runs](/recipes/write/#programs-a-build-runs));
   - the source, the resources and the mirrors are `https`, and download with their hashes;
   - for Apple platforms, every library that calls an API needing a declared reason has a product with a privacy
     manifest declaring it, and no library defines symbols of Apple's private system libraries.
3. **Use a machine that builds the target.** `otok publish` builds the recipe as a project of its own, for every
   platform and architecture it supports, in each of its environments that the machine has: a Mac for Apple, Windows
   (or Linux with clang-cl) for Windows, any of them with the NDK for Android. With a
   [store of your team](/guides/cache/#sharing-builds-between-machines) in its `config.toml`, the recipe's dependencies
   come from the store when it has them; the recipes you publish are always built on this machine (or taken from its
   own cache), since publishing says that they build there, and their sources are fetched from the locations the recipes
   name, unless the store has `publish-sources = true` or you pass `--sources-from-build-cache`
   ([sources in the store](/guides/cache/#sources-in-the-store)). Their builds and sources go to a store with
   `push = true`, those taken from the machine's own cache too.

## Publish

Sign in to GitHub with [GitHub CLI](https://cli.github.com) (`gh auth login`), or set `GITHUB_TOKEN`. Then, in the
checkout of your recipes:

```sh
otok publish --dry-run recipes/cjson/1.7/apple   # build and check, publish nothing
otok publish recipes/cjson/1.7/apple
```

otok builds the recipe from its pushed commit, checks it, and opens a pull request to the index from your fork of it,
adding the entry. The publisher is your GitHub account's name unless `--publisher` names another (an organization you
are a public member of). `--all` publishes every recipe of the checkout that is not published yet.

A recipe is built once in each of its environments that the machine has, and once more for each option set of its
`[[publish.check]]` tables (`recipe.toml`, section 14), all at once. When there are several builds, otok numbers them
and puts a tag before each line of their progress: the number, the environment if the recipe builds in more than one
here, and the options if it has checks (`default` for its defaults). From otok 0.6.3:

```text
[1] building apotocki/gmp 6.3.0-r1 (windows) for windows in windows/msvc
[2] building apotocki/gmp 6.3.0-r1 (windows) for windows in windows/msvc with {assembly = "none", cxx = false}
...
[1 default] building tool make 4.4.1 for windows-x86_64
[2 assembly=none cxx=false] building gmp 6.3.0 for windows-x86_64
```

A tool or a dependency that several builds need is built once, and its lines come with the tag of the build that
builds it. With `--format json` the list of the builds is on standard error and every event carries its `build`
number.

`otok publish --dry-run --no-build --all` builds nothing: it checks every recipe of the checkout as a publication would
before building (pushed, readable, its entry the same as the index's if the index has it) and says which are
published already and which can be published. A script reads it with `--format json`.

## A new upstream version

When the library releases a new version, `otok bump` makes its recipe from the one you have. From otok 0.6.5:

```sh
otok bump recipes/cjson/1.7/apple 1.7.19                                # in place: a version of the same line
otok bump recipes/cjson/1.7/apple 1.8.0 --into recipes/cjson/1.8/apple  # a copy: a new line
```

It writes the new `version` and `revision = 1`, and replaces the version in every input whose location holds it: the
`url` and `mirrors` of an archive, which it downloads to write the new `sha256`, and the `tag` of a git repository,
whose commit it looks up. It finds the version as URLs spell it (`1.92.0`, `1_92_0`, the line `1.92`), never inside
another number. An input whose location does not hold the version is pinned apart from it and stays as it is. Only the
values that change are rewritten: your comments and layout stay. When a file of the new version cannot be downloaded
(the upstream renamed its files), or the source holds the version in a way otok does not replace, it says which input
and writes nothing.

`otok bump` does not check that the patches still apply or that `build.lua` still fits. It warns that the recipe has
patches, and names every line of the directory that still mentions the old version (comments, `build.lua`), for you to
look at. A version that `build.lua` writes into a file or a path is better taken from `slice.version`
([build.lua](/recipes/write/#buildlua)), which follows the recipe. Then build the new recipe before you commit it:

```sh
otok publish --dry-run --working-tree recipes/cjson/1.8/apple
```

`--working-tree` builds the directory as it is, uncommitted, exactly as its publication would: every build and check
of a publication but those that need git (that it is committed and pushed). It never publishes. Once it builds, commit,
push and publish it as usual: the publication of the same files finds the builds of the dry run in the cache and does
not build them again. With `--format json`, both commands give scripts what they did (`otok bump` one document with
each input's old and new location, `publish` its usual events).

## Review

The index's CI checks every pull request without running anything of it: the files hash to the entry, the entry says
what `recipe.toml` says, the inputs download and match. Then:

- **Your first publication** also registers your publisher name, and waits for an index maintainer.
- **Until your publisher is established**, every pull request waits for a maintainer's review. A maintainer makes a
  publisher established once its recipes have shown themselves; from then on, CI merges its pull requests itself.
- Your GitHub account must be at least 30 days old, and the entries per day are limited (the numbers are in the
  index's [`index.toml`](https://github.com/otok-dev/index/blob/main/index.toml)).

A merged entry appears on the catalog and in `otok search` within minutes.

## After publishing

**Entries are permanent.** A published version is never edited or removed, so that every lock that names it keeps
working. To change a recipe, publish it again with its `revision` raised: `otok update` moves projects to it. A new
version of the library is a new entry too, made with [`otok bump`](#a-new-upstream-version). To stop
projects from choosing a version, add an *advisory* to the index for it (withdrawn, broken or security), by a pull
request as for an entry; `otok install` then avoids the version, and `otok audit` reports it in locks that have it.

**Each variant is published on its own**, from a machine that builds its target, with revisions of its own.

**Inputs that go missing are reported.** Every week the index asks whether the inputs of every published version can
still be fetched: the recipe's commit, the source and the resources, without downloading them. A version with one
missing gets a record in the index's
[`availability.toml`](https://github.com/otok-dev/index/blob/main/availability.toml): `otok info` says *inputs
unavailable since …* beside it, and the catalog marks it. A server that does not answer, or answers with an error of
its own, is asked again before a version is marked; the record goes as soon as the input answers again. To clear a
record sooner, for example after a short outage of the server, ask an index maintainer to probe your recipe again:
the index's `probe` workflow takes recipe ids, `apotocki/libacl` for example, and probes those recipes alone in
seconds. If a host is gone for good, publish a new revision with the new location, or with `mirrors`.

By publishing you agree to the index's [terms](https://github.com/otok-dev/index/blob/main/CONTRIBUTING.md): the
entries are public domain (CC0), and the index may fetch, keep and show your recipe's files.
