---
title: config.toml
description: The settings of a machine.
sidebar:
  order: 3
---

Settings that belong to the machine, not to a project. None of them changes what is built: they choose where things
are, which installed toolchain is used, and where inputs are fetched from. The complete description is the
[specification](https://github.com/otok-dev/otok/blob/main/docs/formats/config.md).

| System | File |
|---|---|
| macOS, Linux | `~/.config/otok/config.toml` (`$XDG_CONFIG_HOME/otok/config.toml`) |
| Windows | `%APPDATA%\otok\config.toml` |

The file is optional: without it every key has its default, which is enough on most machines. `OTOK_CONFIG` names
another file. Each key also has an environment variable, which wins over the file; a command-line flag wins over both.
The file is UTF-8; a byte order mark at its start is ignored (otok 0.7.10 and later).

## Examples

A Windows machine whose git is not on the `PATH`, with the NDK and LLVM in places of their own and the cache on another
drive:

```toml
# %APPDATA%\otok\config.toml
git = "C:/Program Files/Git/cmd/git.exe"
android-ndk = "D:/Android/ndk/30.0.14904198"
llvm = "C:/Program Files/LLVM"
visual-studio = "2026"
cache-dir = "D:/otok-cache"
```

A Mac that builds with a beta Xcode and keeps fewer cores for otok:

```toml
# ~/.config/otok/config.toml
xcode = "/Applications/Xcode-beta.app"
jobs = 8
```

For one run only, `otok install -j4` takes four jobs whatever the file or `OTOK_JOBS` say.

A machine of a company network, fetching only from the company's mirror:

```toml
asset-mirror = ["https://artifacts.example.com/otok/{sha256}"]
mirrors-only = true

[[url-rewrite]]
from = "https://github.com/"
to = "https://git.example.com/github/"
```

A machine of a team that shares its builds through a store of its own ([sharing builds](/guides/cache/#sharing-builds-between-machines)):

```toml
[[build-cache]]
url = "http://build-cache.lan:9092"
token-file = "~/.config/team/otok-cache-read-token"
```

Write paths with `/`, or as TOML literal strings in single quotes (`'C:\Program Files\LLVM'`): in double quotes a `\`
starts an escape. A relative path is relative to the directory of `config.toml`; in a variable (`OTOK_CACHE_DIR=../cache`),
to the current directory.

## Keys

| Key | Variable | Meaning |
|---|---|---|
| `jobs` | `OTOK_JOBS` | How many compiler processes run at once; all logical CPUs by default. For one run, `--jobs N` (`-jN`) of `install`, `update` and `publish` goes over both. |
| `cache-dir` | `OTOK_CACHE_DIR` | The [cache](/guides/cache/). |
| `cache-max-age` | `OTOK_CACHE_MAX_AGE` | Days after which unused cache entries are removed, `30`; `0` never. |
| `index` | `OTOK_INDEX` | The recipe index, `view+https://otok-dev.github.io/index` by default; `""` for none. |
| `index-mirror` | `OTOK_INDEX_MIRROR` | Read the index from a copy. |
| `asset-mirror`, `url-rewrite`, `mirrors-only` | | [Where inputs come from](/guides/fetch/). |
| `build-cache` | `OTOK_BUILD_CACHE`, `OTOK_BUILD_CACHE_PUSH`, `OTOK_BUILD_CACHE_PUBLISH_SOURCES`, `OTOK_BUILD_CACHE_PART_SIZE`, `OTOK_BUILD_CACHE_TOKEN` | [Stores of builds shared](/guides/cache/#sharing-builds-between-machines) by a team's machines: tables of `url` (`file:`, `https` or `http`), `push`, `push-local`, `token-file`, `part-size` (default none: [large files cut into parts](/guides/cache/#large-files-in-parts), such as `"64M"`), `sources` (default `true`: [sources too](/guides/cache/#sources-in-the-store)) and `publish-sources` (default `false`: `otok publish` takes the sources of the recipes it publishes from it), asked in their order. `OTOK_BUILD_CACHE` replaces them with its URLs, separated by spaces, read only; `OTOK_BUILD_CACHE_PUSH` pushes to one; `OTOK_BUILD_CACHE_PUBLISH_SOURCES` is `publish-sources` of the stores of the variables; `OTOK_BUILD_CACHE_PART_SIZE` their `part-size`; `OTOK_BUILD_CACHE_TOKEN` is their token. `--no-build-cache` turns them off for one run. |
| `proxy` | `OTOK_PROXY` | An HTTP(S) proxy, by default from `HTTPS_PROXY` and `HTTP_PROXY`. |
| `xcode` | `OTOK_XCODE` | The Xcode that builds for Apple platforms; `DEVELOPER_DIR` and `xcode-select` otherwise. |
| `visual-studio` | `OTOK_VISUAL_STUDIO` | The Visual Studio that builds for Windows: `"2026"`, `"18"` or a path; the newest by default. |
| `android-ndk` | `OTOK_ANDROID_NDK` | The NDK; by default `ANDROID_NDK_HOME`, or the newest of the Android SDK. |
| `llvm` | `OTOK_LLVM` | The LLVM whose clang-cl builds in `windows/clang-cl` and `linux/clang-cl`. |
| `windows-sdk` | `OTOK_WINDOWS_SDK` | For `linux/clang-cl`: the CRT and Windows SDK laid out by `xwin splat`. |
| `git` | `OTOK_GIT` | The git program, when it is not on the `PATH`. |
| `sandbox` | `OTOK_SANDBOX` | `false` to build without the sandbox (as `--no-sandbox`): on a machine that has none, or for a build it stops; every build warns. |
| `virtual-paths` | `OTOK_VIRTUAL_PATHS` | Windows: builds see the cache and their work directories through short drive letters, since Windows' build tools fail on paths over 260 characters; `false` (as `--no-virtual-paths`) gives them the real paths. |
| `keep-build-dirs` | `OTOK_KEEP_BUILD_DIRS` | Keep the work directories of every failed build, not only of the last failure of each slice (otok 0.8.6 and later; before, not only their logs). |
| `color` | `OTOK_COLOR` | `"auto"`, `"always"` or `"never"`. |

An unknown key is a warning, not an error, so one machine can run several versions of otok.
