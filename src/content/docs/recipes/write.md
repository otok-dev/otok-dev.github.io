---
title: Write a recipe
description: A recipe for a library the index does not have, built and tested from a directory of your project.
sidebar:
  order: 2
---

This page writes a recipe for [cJSON](https://github.com/DaveGamble/cJSON), a small JSON parser in C with a CMake
build, for Apple platforms, and uses it from Swift before publishing anything.

## The project

Keep the recipe in a directory of a project that uses it:

```text
hello/
├── otok.toml
└── recipes/cjson/
    ├── recipe.toml
    └── build.lua
```

```toml
# otok.toml
[otok]
format = 1

[apple]
platforms = ["macosx", "iossim"]
deployment = { macos = "14.0", ios = "17.0" }

[deps.cjson]
recipe = { path = "recipes/cjson" }
```

A `path` recipe is read as it is on disk, every time: change it and run `otok install` again.

## recipe.toml

```toml
[recipe]
api = 1
library = "cjson"
name = "cjson"
version = "1.7.19"
revision = 1
license = "MIT"
license-files = ["LICENSE"]
homepage = "https://github.com/DaveGamble/cJSON"
description = "cJSON, an ultralightweight JSON parser in ANSI C."
keywords = ["json"]
linkage = ["static", "dynamic"]

[source]
git = "https://github.com/DaveGamble/cJSON"
commit = "c859b25da02955fef659d658b8f324b5cde87be3"
tag = "v1.7.19"

[platforms]
supported = ["ios", "iossim", "macosx", "catalyst", "tvos", "tvossim", "watchos", "watchossim", "xros", "xrossim"]
build-on = ["macos/xcode"]

[toolchains]
cmake = { version = ">= 3.20", default-recipe = "apotocki/cmake" }
ninja = { version = ">= 1.10", default-recipe = "apotocki/ninja" }

[[product]]
name = "cJSON"
libraries = ["cjson"]
```

- `[recipe]`: `library` is the library's name, as projects write it in `[deps.cjson]`; `name` the recipe's, which with
  the publisher makes its id (`you/cjson`). `version` is the library's, `revision` the recipe's own: 1 for the first
  recipe of a version, raised whenever the recipe changes. `license` is an SPDX expression, and `license-files` are
  copied into the output and listed in the acknowledgements.
- `[source]`: a git repository at a full commit (the `tag` is a help, checked against it), or an archive:
  `url = "…"` with its `sha256`. A private repository can be reached over ssh (`git@host:team/engine.git`), with your
  keys; such a recipe is for your projects, not for the public index. `patches = ["patches/0001-fix.patch"]` applies patches of the recipe directory.
- `[platforms]`: the platforms the recipe builds, and the environments it builds in.
- `[toolchains]`: the programs the build runs, with the recipes that build them. `otok.cmake` needs `cmake` and the
  generator's `ninja`, and refuses to run without them declared.
- `[[product]]`: what consumers get. Here one product, `cJSON`, holding the library `cjson`: on Apple platforms a
  module `cJSON` with all headers of the library. A recipe may have several products, and `defines`, system
  libraries to link (`link = { libraries = ["z"] }`) and Apple frameworks (`apple = { frameworks = ["Security"] }`), some of them under conditions
  ([below](#system-libraries-and-frameworks)).

## build.lua

```lua
function build(slice, options, deps)
    otok.cmake{
        defines = {
            ENABLE_CJSON_TEST = false,
            ENABLE_TARGET_EXPORT = false,
            -- cJSON asks for CMake 3.0, which CMake 4 no longer accepts
            CMAKE_POLICY_VERSION_MINIMUM = "3.5",
        },
    }
    local p = slice.prefix
    local lib = slice.linkage == "dynamic" and "/lib/libcjson.dylib" or "/lib/libcjson.a"
    return { libraries = { cjson = p .. lib }, headers = p .. "/include" }
end
```

`otok.cmake` configures the source with the slice's toolchain file (compilers, SDK, architecture, deployment version;
the slice's flags for C and C++, and for Objective-C and assembly too, so a recipe passes no `CMAKE_OBJC_FLAGS` or
`CMAKE_ASM_FLAGS` of its own), installs into `slice.prefix` with Ninja, and passes `BUILD_SHARED_LIBS` from the linkage the project asked for. The
other helpers are `otok.meson`, `otok.autotools`, `otok.make` and `otok.b2`; `otok.run` runs any program, and
`otok.copy`, `otok.write` and friends work on files inside the build's directories; `otok.decompress` unpacks a `*.xz`
file of the recipe, such as a generated source too large to keep in it as it is.

Leave parallelism to the helpers: otok shares the machine's `jobs` among all the slices building at once, through a
jobserver that Make and Ninja take compile jobs from, and through its own launcher for `b2`'s compilers. A tool without
jobserver support gets a fixed `-j` when its command starts, at least half of `jobs`. A number you give (`jobs` of
`otok.make`, or `-j` in `otok.run`) stays fixed and takes no part in the sharing: the build may then run more compilers
than the machine has cores, or fewer than it could. If you run a build tool with `otok.run`, run it without `-j`: the
environment already carries the jobserver for tools that understand it.

The function returns the libraries by the names products use, and the headers.

A file the build writes itself takes the version from `slice.version` (otok 0.6.6 and later), the recipe's `version`
without the revision, rather than writing it out, so that the next version of the recipe needs no edit of `build.lua`:

```lua
local lines = { "Name: cJSON", "Version: " .. slice.version, --[[ ... ]] }
otok.write(slice.prefix .. "/lib/pkgconfig/cjson.pc", table.concat(lines, "\n") .. "\n")
```

## Build it

```text
$ otok install
...
built cjson 1.7.19 for macosx-arm64 (1.1 s), 3 of 4 slices
built cjson 1.7.19 for iossim-arm64 (1.2 s), 4 of 4 slices
packaging cjson 1.7.19 for apple
output 'Otok': 1 copied, 0 unchanged, 0 removed
```

```swift
import cJSON

print("cJSON \(String(cString: cJSON_Version()))")
```

When a build fails, otok prints the end of its log and keeps the whole log: `otok log cjson` shows it. `-v` shows the
commands each slice runs, `-vv` their output. The work directory of a failed build stays in the cache's `failed/` directory for
you to look into (otok 0.8.6 and later; earlier with `--keep-build-dirs`, which now keeps that of every failure).

On Windows the paths `build.lua` gets (`slice.source`, `slice.prefix`, the dependencies' prefixes, toolchains) are on
short drive letters that only otok and the build's processes see ([Installation details](/start/install-details/#short-paths)): use them
as they are, and do not hand them to a program outside the build.

## Options and dependencies

Options are declared in the recipe and read in `build.lua`:

```toml
[options.utils]
type = "bool"
default = false
doc = "Also build cJSON_Utils (JSON Pointer, Patch and Merge Patch)."
```

```lua
otok.cmake{ defines = { ENABLE_CJSON_UTILS = options.utils, ... } }
```

A dependency on another library is a `[deps]` table of the recipe, with the recipe projects get by default; its build
is found through `CMAKE_PREFIX_PATH`, `pkg-config` and the other helpers' means, and is in `deps.<library>` of
`build.lua`:

```toml
[deps.zlib]
version = "~> 1.3"
default-recipe = "apotocki/zlib"
when = { option = "zlib" }
```

### Static dependencies of a dynamic library

When your library is built dynamic and a dependency static, the dependency's code ends up inside your library, and otok
hides its symbols there: `slice.toolchain.ldflags` of the slice carries `-Wl,--exclude-libs,<archives>` on Linux and
Android and `-Wl,-load_hidden,<archive>` on Apple (a DLL exports only what it names). The helpers pass `ldflags` to the
link. A build linking with commands of its own (nmake, OpenSSL's `Configure`, GN through `otok.run`) passes them itself,
before its libraries: after the build otok compares what your library exports with what its static dependencies define,
which `otok install` warns of and `otok publish` refuses.

If the dependency's functions are part of your library's interface and must stay exported, say so; otherwise they are
hidden even where your build exports them on purpose, and neither the linker nor otok's check tells:

```toml
[deps.pixman]
version = ">= 0.40"
default-recipe = "apotocki/pixman"
export = true
```

`export` belongs to the dynamic library's own recipe and names one library: it stays exported also when another
static dependency of yours depends on it, while its own static dependencies are hidden unless you export them too. In
the recipe of a static library `export` has no effect.

Static libraries on Linux are built with `-fPIC`, so that they can be linked into a shared object.

### Builds that run the archiver themselves

A build is the same on every machine when nothing of the machine or the moment gets into its files. With MSVC otok sees
to it for the compiler and the linker, but `lib.exe` takes `/Brepro` (no time stamps in its archives) on its command
line alone. `slice.toolchain.arflags` holds the archiver's flags of the slice (otok 0.7.16 and later; empty but with
MSVC); the CMake, meson and b2 helpers pass them. A build running the archiver itself, nmake or `Configure` included,
passes them too, with `or {}` for older otok:

```lua
local arflags = slice.toolchain.arflags or {}
if #arflags > 0 then table.insert(configure, "ARFLAGS=/nologo " .. table.concat(arflags, " ")) end
```

### Dependencies of a tool

A tool recipe's dependencies, and those of every recipe built for a tool, are built static, so that the program needs
nothing beside it. A dependency whose recipe builds only dynamic libraries, such as Tcl/Tk for Python's `tkinter`, is
asked for dynamic in the table of the recipe that needs it (otok 0.7.6 and later); without that, resolution fails. The
build then finds a dynamic library in `deps.<library>` (`deps.tcl-tk.linkage == "dynamic"`) and puts it where the
program finds it, beside it in `slice.prefix`:

```toml
[deps.tcl-tk]
version = "~> 8.6"
default-recipe = "apotocki/tcl-tk"
linkage = "dynamic"
```

When a static library ends up inside two dynamic libraries of an output, or inside one and in the project's `[deps]`,
the consumer gets its code twice, and otok warns of it ([Static or dynamic](/guides/options/#static-or-dynamic)): two
copies of OpenSSL each have their own initialization and error queue. A library that keeps no global state that
changes after it is loaded, whose tables are constant and whose objects the caller makes and frees, says so in its
recipe, and its copies are not reported (otok 0.7.0 and later):

```toml
[recipe]
# …
independent-copies = true
```

zlib, libpng, libjpeg, PCRE2, Brotli, zstd, LZ4, XZ, FreeType and HarfBuzz are such libraries; OpenSSL, SQLite (two
copies on one database file break each other's locks), libxml2, curl, protobuf, Abseil and ICU are not.

## CMake names

CMake projects find cJSON as its own build installs it: `find_package(cJSON)`, which sets `CJSON_INCLUDE_DIRS` and
`CJSON_LIBRARIES`. A `[cmake]` table gives such names to projects that use otok's provider
([CMake projects with find_package](/guides/cmake/)), so they keep their `find_package` calls:

```toml
[cmake.cJSON]
targets = { "cJSON::cjson" = "cJSON" }
variables = { CJSON_INCLUDE_DIRS = { include = "cJSON" } }
```

The table's name is the package of `find_package`; each target of `targets` links the products it names, and the
package's `_LIBRARIES` are its targets. A target name holds `::`, so that it cannot clash with a target of the
consumer's own: cJSON's own `cjson` cannot be given, and `cJSON::cjson` is otok's. Three forms of a key cover the
usual cases:

| Key | The targets |
|---|---|
| `"ZLIB::ZLIB"` | that one |
| `"ZLIB::{ZLIB,ZLIBSTATIC}"` | one per alternative of the braces; an alternative may be empty: `"LZ4::lz4{,_static,_shared}"` |
| `"absl::*"` | every target of the form that the library's own build exports, read from its installed CMake files when it is packaged: for libraries with many targets, such as Abseil's two hundred |

A pattern takes every target of its namespace, also those a library defines over its own dependencies
(`CURL::OpenSSL_Crypto` of curl's package): such libraries list their targets.

`components` gives the components of `find_package(<package> COMPONENTS …)` by the products each needs. A key is a
component's name, or one group of braces with its alternatives, each a component of its own, as the keys of `targets`
take them; components have no namespace, so the braces may stand anywhere in the name:

```toml
[cmake.OpenCV]
targets = { "OpenCV::OpenCV" = "OpenCV" }

[cmake.OpenCV.components]
"{core,calib,dnn,imgproc,world}" = "OpenCV"
"{SSL,Crypto}" = "OpenSSL"
```

There is no star for components: a package's components are the ones its find module asks for, so a pattern would
accept names the library does not have. `variables` adds variables: a product name for its link items,
`{ include = "<product>" }` for its include directories.

A library known under two names, CMake's find module's and its own config's (`JPEG` and `libjpeg-turbo`), has a table
for each. The names are data about the library, the same in every variant of the recipe; a project can replace them
with `cmake` in its `[deps]` table.

## Header-only libraries

A library that is only headers has a product without libraries, `libraries = []`, and a `build` that copies the
headers into `slice.prefix`:

```toml
[[product]]
name = "TomlPlusPlus"
libraries = []
link = { runtime = "c++" }
```

`link = { runtime = "c++" }` says that the product needs the C++ standard library, without naming it: otok links
the target's (libc++ on Apple platforms, libstdc++ on Linux) where a consumer's linker would not on its own, in the
SwiftPM package and, in `otok-config.cmake`, for a target that CMake links with the C or Swift driver.

```lua
function build(slice, options, deps)
    otok.copy(slice.source .. "/include/toml++", slice.prefix .. "/include/toml++")
    return { libraries = {}, headers = slice.prefix .. "/include" }
end
```

Such headers are the same for every platform, architecture and configuration, so otok builds a package whose products
are all header-only once per target, in one slice named `headers`, and gives it to every platform:

```text
$ otok install
...
built tomlplusplus 3.4.0 for headers (0.1 s)
```

That slice has no compiler: `slice.headers` is true, `slice.platform`, `slice.arch`, `slice.configuration` and
`slice.linkage` are nil, `slice.toolchain` has only `env`, and `otok.cmake`, `otok.meson`, `otok.autotools`,
`otok.make` and `otok.b2` refuse to run. `otok.run`, the file functions and the programs of `[toolchains]` work, and
`build_tools` is not run. Its cache entry is shared by projects of every configuration, linkage and environment of
the target.

A library whose headers need a compiler to be made (a configure test that writes `config.h`) builds every slice as
usual with `headers-slice = false` in `[recipe]`; `headers-slice = true` says the recipe expects one slice, and makes it
an error when a product holding libraries is chosen.

A library that can be header-only or compiled offers both, with an option and a product of headers only that the
compiled product depends on, as [Boost's recipe](https://github.com/otok-dev/recipes/tree/main/recipes/boost/1.92) does:

```toml
[options.compiled]
type = "bool"
default = false
doc = "Compile the implementation into a library, linked through TomlPlusPlusLib."

[[product]]
name = "TomlPlusPlus"
libraries = []
link = { runtime = "c++" }

[[product]]
name = "TomlPlusPlusLib"
libraries = ["tomlplusplus"]
headers = false              # its headers are those of TomlPlusPlus
depends = ["TomlPlusPlus"]
when = { option = "compiled" }
```

Without the option only `TomlPlusPlus` is chosen, and the package is built in one slice; with it, every slice is
built. When the compiled library needs a definition in its consumers (`TOML_HEADER_ONLY=0`), write it into the
installed headers in `build.lua`, so that every consumer sees it: a product's `defines` reach C++ consumers on Apple
platforms only through Clang modules.

## Variants that exclude each other

Some libraries come as variants of one interface, and a program links one of them: Boost.Test's
`unit_test_framework`, `test_exec_monitor` and `prg_exec_monitor`, or Boost.Stacktrace's backends. Their products name
one group with `alternatives`:

```toml
[[product]]
name = "BoostStacktraceBasic"
libraries = ["stacktrace_basic"]
headers = false
depends = ["Boost"]
alternatives = "stacktrace"

[[product]]
name = "BoostStacktraceNoop"
libraries = ["stacktrace_noop"]
headers = false
depends = ["Boost"]
alternatives = "stacktrace"
```

No product may hold two products of one group through `depends`. The products of a recipe that depends on this one
hold none of the group's libraries: the consumer links the variant it wants by naming its product
(`otok::BoostStacktraceBasic`, `OtokProducts`, a SwiftPM product), or Boost's auto-linking picks it on Windows. A
library that a product outside the group also holds, such as Boost's `exception`, stays in the dependents' products.

## Defines

A product's `defines` are the macros its headers need in whoever includes them: a library's headers on Windows often
declare its functions `dllimport` unless a macro says the library is static. A define may hold only for one linkage
of the recipe's library, or for some options:

```toml
[[product]]
name = "LZMA"
libraries = ["lzma"]
# lzma.h declares its functions dllimport unless LZMA_API_STATIC is defined
defines = [{ define = "LZMA_API_STATIC", when = { linkage = "static" } }]
```

`linkage` may be tested in the `when` of `defines` only, alone or with options and `not`. The defines reach the
project's build through otok's files (`otok-config.cmake`, `otok.props`, the module on Apple), and the builds of the
recipes that depend on the library: each of their slices is compiled with the defines of its dependencies' products,
and theirs, as `-D<define>` in `slice.toolchain.cflags` and `cxxflags`, which every helper passes on; `build.lua` also
finds them in `deps.<library>.defines`. So a recipe need not rewrite its installed headers for its dependents, nor
add the macro in the builds of other recipes.

## System libraries and frameworks

A product names what its consumers link besides its own libraries: system libraries in `link`, Apple frameworks in
`apple`. Either may hold only under a condition, written as a table with `when`:

```toml
[[product]]
name = "Net"
libraries = ["net"]
link = { libraries = ["z", { library = "iconv", when = { option = "idn" } }] }
apple = { frameworks = [
    "CoreFoundation",
    # the watchOS SDK has no SystemConfiguration
    { framework = "SystemConfiguration", when = { not = { platform = ["watchos", "watchossim"] } } },
    { framework = "Security", when = { option = "tls", is = "openssl" } },
] }
```

The `when` of a framework tests options and the platform. It cannot tell a device from its simulator (`ios` and
`iossim`, `tvos` and `tvossim`, `watchos` and `watchossim`, `xros` and `xrossim`), since SwiftPM's
`.when(platforms:)` names them as one; Mac Catalyst (`catalyst`) is a platform of its own. `Package.swift` links such a
framework on the platforms where it holds, and so does `otok-config.cmake`. A framework that holds on a platform whose
SDK does not have it is a problem of the output: `otok install` warns of it, and `otok publish` refuses the recipe, so
that apps do not find it out at link time.

### What a build may load

After each build for Linux or an Apple platform, otok reads what its dynamic libraries and programs load (builds for
Android and Windows see only the libraries of the NDK, or of the CRT and the Windows SDK). Each must be:

- the system's C or C++ runtime: `libc.so.6`, `libm.so.6`, `libstdc++.so.6` and the like on Linux, everything in
  `/usr/lib/` and `/System/` on Apple platforms;
- a library of the same build or of a dependency, direct or not;
- a library named in `link`: `z` allows `libz.so.1`;
- a library of the pkg-config modules of `[system]` (below).

Anything else fails the build with a message like `… loads 'libpng16.so.16', which is neither its slice's, nor a
dependency's, nor the system's`. The build found a library installed on the build machine, which the machines running
your output may lack, or have in another version. Make it a dependency with a recipe of its own (`[deps]`), or turn
the feature that wants it off. Name a library in `link` only when it is an interface of the system itself, one the
program must use as the machine has it, such as `pam` or `crypt`: what `link` names comes from the machines, in
versions no lock records.

### What a build takes of the system

A build for Linux sees nothing of the machine through pkg-config, and finds no library of it unless the recipe says
so. A library that must use interfaces of the system, the window system, OpenGL, fontconfig, CUPS, names their
pkg-config modules in `[system]`, with the packages that give them on the distributions you know (otok 0.7.0 and
later):

```toml
[system]
pkg-config = ["xcb", "xkbcommon-x11", "fontconfig", "gl", { module = "cups", when = { option = "print" } }]
packages = { debian = ["libxcb1-dev", "libxkbcommon-x11-dev", "libfontconfig-dev", "libgl-dev", "libcups2-dev"],
    fedora = ["libxcb-devel", "libxkbcommon-x11-devel", "fontconfig-devel", "mesa-libGL-devel", "cups-devel"] }
```

Before each build otok asks the machine's pkg-config for them. A missing one fails at once, naming the modules and,
for the distribution of `/etc/os-release` (or one its `ID_LIKE` names), the packages:

```text
error: qtbase 6.12.0: the build machine lacks the pkg-config modules xcb-cursor, cups of [system] (recipe-toml.md 3.3);
on ubuntu (debian): libxcb1-dev libxcb-cursor-dev …
```

The build's pkg-config then finds these modules and those they require, and nothing else of the machine; their
versions are in the key of the slice, so a build against other versions of the system's libraries is another build,
also in a shared build cache; and the libraries of their `Libs` pass the check above. `[system]` is for `linux`
recipes only. The libraries of `[system]` come from the machines your output runs on, in whatever versions they have:
name only interfaces every such machine has.

### Programs a build runs

The helpers run only the programs of `[toolchains]`, but the build's own tools run others by name: a configure script
runs perl and m4, meson runs ninja and pkg-config, GCC runs make for a link with LTO. On macOS and Linux each of
them finds the toolchain the recipe declares, and nothing else of what the machine has installed (otok 0.8.0 and
later). Of the system's directories (`/usr/bin`, `/bin`, `/usr/sbin`, `/sbin`, `/usr/local/bin`) a build sees the base
programs alone: the shell, the POSIX utilities and coreutils (`sed`, `awk`, `grep`, `find`, `diff`, `patch`…), the
archivers (`tar`, `gzip`, `bzip2`, `xz`), and the compilers and binutils of its build environment. bison, flex, perl,
python3, pkg-config or cmake there are not found, whether the machine has them or not, so a configure script that only
looks for one takes the same path on every machine. On Windows, the builds of `windows/msvc` and `windows/clang-cl` see
Visual Studio's environment without the CMake and Ninja of the IDE, its vcpkg and its test tools, so a build on a
machine with the full Visual Studio finds what one with the Build Tools alone finds (otok 0.8.4 and later). A program the build needs comes from the tool recipe that builds
it, declared in `[toolchains]`:

```toml
[toolchains]
make = { version = ">= 3.81", default-recipe = "apotocki/make" }
perl = { version = ">= 5.30", default-recipe = "apotocki/perl" }
```

When a build fails because it looked for one of the hidden programs, otok says so:

```text
hint: the build looked for 'bison', which this machine has but builds do not see: …
```

The directories of the build environment itself stay as they are: Xcode's, the Android NDK's, LLVM's. Xcode brings
some programs that tool recipes build (python3, bison, m4); when a build runs one of them without the recipe declaring
it, otok says so after the build:

```text
warning: the build of ffmpeg ran programs of this machine that its recipe does not declare in [toolchains]:
python3 ('/Applications/Xcode.app/Contents/Developer/usr/bin/python3'); declare each with the tool recipe that builds it …
```

`otok install` warns, and `otok publish` refuses the recipe: the program's version is in no key. Declare the program
with the recipe that builds it, or, when the build only looks for it and does not need it, say so with `false`; the
build then finds none:

```toml
[toolchains]
perl = false  # configure runs 'perl -v' whatever its options; perl makes only the documentation, disabled here
```

A recipe with `false` needs otok 0.7.7 or later. CMake's `FindPython` looks for versioned names too (`python3.12`) once
`python3` fails, so for a CMake project that only looks for Python, turn the search off instead:
`CMAKE_DISABLE_FIND_PACKAGE_Python3 = true` in the defines of `otok.cmake` (or the project's own switch, such as
OpenCV's `OPENCV_PYTHON_SKIP_DETECTION`).

## Tools

A recipe can also build programs that run on the build machine: a code generator, a compiler. Other recipes then
run them during their builds, and projects can deliver them to their own builds
([Tools for your own build](/guides/tools/)). Name the programs in `[tool]`:

```toml
[tool]
programs = ["protoc"]
```

A tool is built in the *tool slice*: for the build machine, static, in release, with `slice.is_tool` true. A recipe
that is both a library and a tool builds its programs there only, and returns them beside its libraries:

```lua
local out = { libraries = libraries, headers = slice.prefix .. "/include" }
if slice.is_tool then
    out.programs = { protoc = slice.prefix .. "/bin/protoc" .. (slice.os == "windows" and ".exe" or "") }
end
return out
```

A program only some users need can depend on an option (otok 0.8.8 and later). Otherwise every tool that links the
library builds the program too:

```toml
[options.server]
type = "bool"
default = false
doc = "Build the server."

[tool]
programs = ["protoc", { program = "server", when = { option = "server" } }]
```

`when` tests options and `os`. `build` returns the programs whose condition holds, and no others:
`if slice.is_tool and options.server then`. An older otok does not see a version of the recipe written this way and
keeps using the versions it can read.

Tool slices are built by the target of the machine's system (`macosx` of `apple` on a Mac, `linux`, `windows`), so a
tool for every machine needs a variant for each of these three. `apotocki/protobuf` is an example of a library that is
also a tool.

A tool without products names the system libraries its programs load in `[tool] link` (otok 0.6.8 and later), as a
product does in its `link` ([What a build may load](#what-a-build-may-load)). nginx checks the password hashes of
`auth_basic` with the system's `crypt()`, which on Linux is in libxcrypt's `libcrypt.so.1`, not in the C library:

```toml
[tool]
programs = ["nginx"]
link = { libraries = [{ library = "crypt", when = { option = "crypt" } }] }
```

The build machine needs the library's headers (`libcrypt-dev`), since otok does not install packages of the system; a
recipe whose build goes on without the library when it finds none should check that it found it, and fail otherwise,
or name its pkg-config module in `[system]` ([What a build takes of the system](#what-a-build-takes-of-the-system)),
which otok checks before the build.

## Libraries with their own installation

A library whose consumers use its own installation rather than products says `consumer = "tree"`: its CMake package
is an API, or it finds programs and plugins from where it is installed ([Libraries with their own
installation](/guides/trees/); otok 0.7.0 and later, `linux`, `windows` and `macosx`). Such a recipe has no
`[[product]]` and no `[cmake]`; its `build` installs the library into `slice.prefix` and returns that directory as
`tree`. qtbase's recipe is the example here:

```toml
[recipe]
# …
linkage = ["dynamic"]
consumer = "tree"
tree-group = "Qt"
```

```lua
function build(slice, options, deps)
    otok.cmake{ defines = { QT_BUILD_EXAMPLES = false, QT_BUILD_TESTS = false } }
    return { tree = slice.prefix }
end
```

- **Groups.** The trees of the libraries of one `tree-group` (the library's name by default) are laid over each other
  in `<output>/<group>/`, for libraries whose modules install into one prefix. A module is a recipe of its own that
  depends on the base library, finds its tree through `CMAKE_PREFIX_PATH` as any dependency, and installs only its own
  files: qtsvg over qtbase. One path in two trees with other contents is an error.
- **What otok checks.** Every binary of the tree as it checks returned libraries ([What a build may
  load](#what-a-build-may-load)), and every text file: one naming the work directory or otok's cache fails the build,
  since the tree is moved once built. An installation that writes its build prefix into its files is rewritten by the
  recipe (qtbase's does it for a few CMake, qmake and script files). The system libraries the tree loads come from
  `[system]` ([What a build takes of the system](#what-a-build-takes-of-the-system)), or from `[tree] link =
  { libraries = [...] }` for one without a pkg-config module.
- **CMake packages.** otok lists the packages of the tree (`lib/cmake/<name>/`, `share/cmake/<name>/`) when it packages
  it, and the provider answers them from the tree.
- **Windows: both configurations in one slice.** A library that names its debug files apart and records both
  configurations in its CMake files, as Qt does (`Qt6Cored.dll`), is built for a project of `debug` and `release` in
  one slice of both: `slice.configuration` is nil and `slice.configurations` is `{ "release", "debug" }`, `otok.cmake`
  builds once with Ninja Multi-Config and installs each configuration, and `deps.<library>.configurations.debug` and
  `.release` give each dependency's slices. A dependency found through `CMAKE_PREFIX_PATH` is its release build; a
  recipe that must link the debug one in the debug configuration makes imported targets of both, as
  [qtbase's recipe](https://github.com/otok-dev/recipes/tree/main/recipes/qtbase/6.12) does. On Linux each
  configuration is a slice and a tree of its own.
- **macOS: a tree per architecture.** Trees of `apple` are for `macosx` alone, one architecture each
  (`macosx-arm64`), one configuration as every slice of `[apple]`. The tree is what the build installed: frameworks
  or dylibs as the library makes them, not XCFrameworks, and nothing of it in `Package.swift`; otok signs nothing of
  it. A library that needs a newer macOS than publication's default deploys says so with `[publish.apple] deployment =
  { macos = "14.4" }`, and its `build.lua` refuses a project's lower `deployment` with a message naming the version.
- **Builds that run what they build.** Qt runs the tools it builds while it builds, so a tree of another architecture
  than the build machine's is a cross build it cannot make alone. Publication builds every architecture the recipe
  allows: such a recipe keeps `[platforms] architectures` to those its build machines build natively
  (`architectures = { windows = ["x86_64"] }`), and a project asking for another is refused when it resolves.

## Other targets

This recipe is for Apple platforms. The same library for Windows is a second recipe of the same name, its variant
for that target, usually with the same `build.lua`: copy the directory, set `supported = ["windows"]` and
`build-on = ["windows/msvc"]`, and return the `.lib` (and, when dynamic, the DLL with `{ link = …, runtime = … }`).
Look at how the [recipes of the index](https://github.com/otok-dev/recipes) do it for each target.

## The full description

The [recipe.toml](https://github.com/otok-dev/otok/blob/main/docs/formats/recipe-toml.md) and
[build.lua](https://github.com/otok-dev/otok/blob/main/docs/formats/build-lua-api.md) specifications describe every
key and function.
