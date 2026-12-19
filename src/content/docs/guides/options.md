---
title: Options, linkage and profiles
description: Choose what each library is built with, and keep variants of the build in profiles.
sidebar:
  order: 1
---

Everything that changes what is built is in `otok.toml`: the options of each library, static or dynamic linkage,
configurations, compiler flags and language standards. Machine settings never change the output, so the same
`otok.toml` and `otok.lock` build the same libraries everywhere.

## Options

A recipe declares options: booleans, integers, strings, lists, files. `otok info` shows them:

```sh
otok info apotocki/boost
```

```text
options of 1.92.0 (every variant):
  icu        bool  default false
  libraries  list  default []     of atomic|charconv|chrono|...|url|wave
```

Set them in the library's table:

```toml
[deps.boost]
recipe = "apotocki/boost"
version = "~> 1.92"
options = { libraries = ["json", "program_options"], icu = true }
```

or, when there are many, as a table of its own:

```toml
[deps.boost.options]
libraries = ["json", "program_options"]
icu = true
```

An unknown option or a value of the wrong type is an error before anything is fetched. An option you do not set takes
the recipe's default, unless another library that depends on it asks for a value. Two libraries asking for different
values is an error that names both; `otok why <library>` shows who asked for what.

An option of type `file` takes a file of your project, whose contents become part of the build (ICU's data filter):

```toml
[deps.icu4c]
recipe = "apotocki/icu4c"
version = "~> 79.1"
options = { data = "file", data-filter = "icu-filter.json" }
```

## Static or dynamic

Libraries are static unless you say otherwise. A target table sets the default for its libraries, and a library's
table overrides it:

```toml
[windows]
build-on = ["windows/msvc"]
linkage = "dynamic"

[deps.lz4]
recipe = "apotocki/lz4"
version = "~> 1.10"
linkage = "static"
```

A linkage you choose for one library, in its `[deps]` table, must be one its recipe offers (`[recipe] linkage`);
otherwise resolution fails. The target table's linkage is a preference for all the others: a library whose recipe
builds only the other linkage gets that one, and `otok install` says so. On Apple platforms a dynamic library is a
framework inside its XCFramework, which Xcode embeds and signs in your app.

### Static libraries inside dynamic ones

A dynamic library holds a copy of the static libraries it links. Ask for dynamic curl on Apple, where the recipes of
OpenSSL and libssh2 build static libraries only:

```toml
[apple]
platforms = ["ios", "iossim", "macosx"]
deployment = { ios = "16.0", macos = "13.0" }
linkage = "dynamic"

[deps.curl]
recipe = "apotocki/curl"
version = "~> 8.23"
```

```text
note: libssh2: static, its recipe builds no dynamic library for 'apple'
note: openssl: static, its recipe builds no dynamic library for 'apple'
```

curl's framework holds OpenSSL and libssh2, and otok hides their symbols in it: the framework exports curl's functions
only, so another OpenSSL in your app cannot get calls meant for curl's, nor the reverse. The product `CURL` gives you
their headers but not their code. If you call OpenSSL yourself, name it in `[deps]`, and you get its code a second time:
two copies with their own global state, and an object of one (the `SSL_CTX` curl hands to a callback) is no object of
the other. otok counts the copies:

- a library static because its recipe has no dynamic build, which nobody chose, with two copies or more is an error,
  and the output is not written;
- a library you chose static (`linkage = "static"` in its `[deps]` table, or asked for by a recipe) with two copies or
  more is a warning: you said so.

Libraries without global state that changes, such as zlib or libpng, are not counted: their recipes say that copies do
not disturb each other (`independent-copies`, otok 0.7.0 and later), and Qt's modules each hold one, as Qt's own
build does with the copies it bundles.

The error names the ways out: `linkage = "static"` for the library to take the copies; `linkage = "static"` for the
dynamic libraries holding it, so that none is inside them; or `link = false` for the library if you name it only for
its version, options, flags or data (below). A dynamic library that is no dependency of your project is set in a
profile (below).

A static library that only dynamic libraries hold, and that you do not name in `[deps]`, does not exist for your build:
its headers and licenses stay in the output, but it has no products, `otok::` targets or CMake package of its own, and
its archives are left out. `otok metadata` marks it `"hidden": true` in its output, so a script knows before
`otok install`.

Sometimes you need such a library in `[deps]` without linking it: for an option only your project can give, or for its
data files. An Android app whose shared library holds ICU still needs ICU's data file, built with the app's own filter:

```toml
[deps.app-core]
recipe = { git = "https://example.com/recipes.git", rev = "<commit>", path = "app-core" }  # holds ICU
linkage = "dynamic"

[deps.icu4c]
recipe = "apotocki/icu4c"
version = "~> 79.1"
options = { data = "file", data-filter = "icu-filter.json" }
link = false
```

With `link = false` (otok 0.7.12 and later) the entry chooses the library's version, options, flags and linkage as
usual, but your build does not link it, so its own products are no second copy and nothing is reported. Unless
something else makes it exist (a static library of yours whose products hold it, or a dynamic build of it), it is left
out as above, and its data files stay: `Otok/icu4c/data/icudt79l.dat` for the app's assets, `Otok_icu4c_DATA_DIR` in
CMake. Without anything holding it, a library may be named so for its data files alone. Two dynamic libraries each
holding a copy are still reported.

## Configurations

Apple, Android and Linux builds are `release` unless you ask for more. On Windows a program built in Debug links the
debug CRT, and the libraries must match it, so a Windows project usually builds both:

```toml
[windows]
build-on = ["windows/msvc"]
configurations = ["debug", "release"]
```

The `release` libraries go to `lib/`, the `debug` ones to `debug/lib/`. `[apple]` takes one configuration: SwiftPM
binary targets cannot vary by configuration, and apps link release libraries in their debug builds.

## Platforms and architectures

A target table lists the platforms and, when you want fewer than all, the architectures:

```toml
[apple]
platforms = ["ios", "iossim", "macosx"]
architectures = { iossim = ["arm64"], macosx = ["arm64"] }
deployment = { ios = "16.0", macos = "13.0" }

[android]
architectures = { android = ["arm64-v8a", "x86_64"] }
deployment = { android = "24" }
```

A library can be narrowed to some of the platforms, with everything only it depends on:

```toml
[deps.libssh2]
recipe = "apotocki/libssh2"
version = "~> 1.11"
platforms = ["macosx"]
```

## Compiler flags

`cflags`, `cxxflags` and `ldflags` pass flags to the builds of the libraries, for every library of a target or for
one library:

```toml
[apple]
cflags = ["-fno-omit-frame-pointer"]

[deps.openssl]
cflags = ["-DOPENSSL_SMALL_FOOTPRINT"]
```

They come after otok's own flags, so a flag where the last one wins (`-O2`, `-D` of the same macro) is yours. Flags
that choose the platform (`-target`, `-arch`, `-isysroot`, `--sysroot`, `-m…-version-min`) are otok's and are refused.
Flags change the build, not the resolution: they are not in `otok.lock`.

## Language standards

To build every library of a target with the C++ standard of your code:

```toml
[android]
cxx-standard = 23
```

`c-standard` does the same for C. Without them, each target gets the lowest standard every recipe allows, which
`otok install` prints. A recipe that cannot build with the standard you ask for is an error before anything is built.
`-std=` in flags is refused: the standard is a key of its own. GCC and Clang get its GNU dialect, `-std=gnu++23`, as
they use without a flag, so that code written for them keeps its extensions (`asm`); MSVC gets `/std:c++latest`. In
CMake builds CMake chooses the flag itself from `CMAKE_CXX_STANDARD`, which otok sets (MSVC: `/std:c++23` where the
compiler has it), and the configure checks of the project are compiled in the standard too.

## Profiles

A profile is a named set of changes, chosen with `--profile`:

```toml
[profile.ci]
apple = { platforms = ["iossim"] }

[profile.asan.apple]
cflags = ["-fsanitize=address"]

[profile.dll.deps.lz4]
linkage = "dynamic"
```

```sh
otok install --profile ci
```

A profile may change the platforms, architectures, deployment versions, configurations, linkage, flags, standards and
options. It cannot add or remove libraries or change their versions or recipes: one `otok.lock` serves every profile,
and `otok fetch` fetches the inputs of all of them at once. A profile's flags are added to the base flags; anything
else it sets replaces the base value.

A profile's `deps.<library>` names a library of `[deps]`, with one exception: the linkage of a library your project
does not name, a dependency of a dependency, adds no library and may be set alone:

```toml
[profile.static-ssh.deps.libssh2]
linkage = "static"
```
