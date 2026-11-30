---
title: Libraries with their own installation
description: Libraries whose own installation is their interface, such as Qt, with its CMake API, plugins and deployment tools, on Windows, Linux and macOS.
sidebar:
  order: 10
---

Most libraries reach your project as products: headers and binaries in otok's layout, linked through `otok::<product>`
or the names of `find_package`. Some libraries cannot be used that way, because their installation itself is what their
users work with: a CMake package that is an API rather than a list of targets, programs and plugins found at run time
from where the library is. Such a library comes as its own installed tree, laid out as its build installed it, and your
project uses it as it would use an installation of that library on the machine (otok 0.7.0 and later; Windows, Linux
and macOS).

Qt is the first library delivered this way, and the example of this page. Its CMake package gives `qt_add_executable`,
`qt_add_resources`, AUTOMOC through `Qt6::moc` and `qt_generate_deploy_app_script`, and Qt loads its plugins at run time
from `plugins/` beside its libraries.

## Using one

A library of a tree is a `[deps]` table like any other:

```toml
[otok]
format = 1

[windows]
build-on = ["windows/msvc"]
configurations = ["debug", "release"]

[deps.qtbase]
recipe = "apotocki/qtbase"
version = "~> 6.12.0"

[deps.qtsvg]
recipe = "apotocki/qtsvg"
version = "~> 6.12.0"
```

Your CMake project uses the library's own package, through otok's [dependency provider](/guides/cmake/):

```cmake
cmake_minimum_required(VERSION 3.28)
project(hello LANGUAGES CXX)

find_package(Qt6 REQUIRED COMPONENTS Widgets Svg)
qt_standard_project_setup()

qt_add_executable(hello main.cpp)
qt_add_resources(hello icons PREFIX / FILES logo.svg)
target_link_libraries(hello PRIVATE Qt6::Widgets Qt6::Svg)
```

```sh
otok install
cmake -S . -B build -DCMAKE_PROJECT_TOP_LEVEL_INCLUDES=Otok/otok-provider.cmake
cmake --build build --config Debug
```

The provider answers `find_package(Qt6 …)`, and every call the package makes inside it (`Qt6Core`, `Qt6CoreTools`, …),
from the tree in the output, whatever the call says of paths: no `CMAKE_PREFIX_PATH` or `Qt6_DIR` is needed. The
packages the tree finds for itself (`PNG`, `ZLIB`, a library of your output) come from otok's output as any other.

## The output

Libraries that install into one prefix in their usual builds, such as Qt's modules, form a group whose trees are laid
over each other in one directory:

```text
Otok/
  Qt/
    x86_64/            bin, lib, include, plugins, mkspecs, … of qtbase and qtsvg
    licenses/qtbase/
    licenses/qtsvg/
  otok-provider.cmake
  …
```

The group's name comes from the recipes (`Qt`). On macOS a tree is named after the platform and the architecture,
`Otok/Qt/macosx-arm64/`, one architecture each: the provider takes the one of `CMAKE_OSX_ARCHITECTURES`, or of the
machine when it is not set, and refuses a universal build (`arm64;x86_64`). One path in two trees of a group with other
contents is an error when the output is written. `Acknowledgements.md` lists the trees with their licenses, and `otok metadata` gives each
output's `tree` (its group and trees) beside `dir`.

## Configurations

A tree holds what the library's build makes of each configuration. On Windows a project of `debug` and `release` gets
one tree of both when the library names its debug files apart: Qt's debug libraries have the suffix `d`
(`Qt6Cored.dll`), and Visual Studio's generator links them in Debug and the release ones in Release. On Linux each
configuration is a tree of its own, `x86_64` and `x86_64-debug`, which the provider chooses by `CMAKE_BUILD_TYPE`. On
macOS a project builds one configuration, as for every library of `[apple]`.

## Options and dependencies

A tree's recipe has options and dependencies as any recipe, and its dependencies come from otok's recipes: Qt's are
built dynamic, with zlib, libpng, libjpeg-turbo, HarfBuzz, PCRE2, Brotli and zstd from otok's recipes, static inside
Qt's libraries instead of the copies Qt bundles; on Windows FreeType too, on Linux OpenSSL inside the TLS plugin
(Windows uses Schannel). On macOS Qt's libraries are frameworks, fonts come from Core Text, collation from Core
Foundation, zlib from the SDK, and TLS from OpenSSL inside its plugin, the default backend, with Secure Transport
beside it, and no Vulkan (Qt takes it from MoltenVK there); Qt 6.12 needs `deployment = { macos = "14.4" }` or later, and its recipe says so when the project's is lower.
An option adds what not every project wants:

```toml
[deps.qtbase]
recipe = "apotocki/qtbase"
version = "~> 6.12.0"
options = { icu = true }   # Linux: ICU inside QtCore (about 30 MB), collation by the rules of each language
```

`otok info apotocki/qtbase` lists a recipe's options.

## Running and shipping

A library of a tree finds its parts from where its libraries are, so a program run from the build tree works once
they are found: on Windows put the tree's `bin` (`Otok\Qt\x86_64\bin`) in `PATH`, or copy what deployment copies; on
Linux and macOS CMake's build RPATH already points at the tree.

Shipping is the library's own: for Qt, `windeployqt` of the tree (`Otok\Qt\x86_64\bin\windeployqt.exe app.exe`)
copies the DLLs and the plugins your program needs, `macdeployqt` (`Otok/Qt/macosx-arm64/bin/macdeployqt app.app`)
copies the frameworks and plugins into the bundle, and `qt_generate_deploy_app_script` does it from CMake on every
system. otok signs nothing of a tree: sign the bundle as you sign your app. otok's `otok_copy_runtime_dlls` copies DLLs, not plugins: a Qt program without `platforms/` beside it does not
start.

## Interfaces of the system

On Linux a library may use interfaces of the system that every desktop has; Qt uses X11 through xcb, OpenGL,
fontconfig with FreeType, CUPS, X11's session management, and D-Bus, which Qt loads at run time where it is. The
machine that builds needs their development packages. otok checks them before building, and when one is missing it
says which and how to get them on your distribution:

```text
error: qtbase 6.12.0: the build machine lacks the pkg-config modules xcb-cursor, cups of [system] (recipe-toml.md 3.3);
on ubuntu (debian): libxcb1-dev libxcb-cursor-dev …
```

The machines that run your program need the libraries themselves (on Debian and Ubuntu `libxcb-cursor0` is one that is
not always installed). Their versions are part of what otok builds against, so a build cache shared between machines
keeps builds against different system libraries apart. This is not particular to trees: any Linux recipe may take
interfaces of the system ([What a build takes of the system](/recipes/write/#what-a-build-takes-of-the-system)).

## Without CMake

The tree is an installation of the library like any other, so a build that is not CMake uses it as it would use one on
the machine. Qt's qmake is in the tree and knows where it is:

```sh
Otok/Qt/x86_64/bin/qmake app.pro
make                                  # nmake or jom on Windows
```

qmake runs moc, rcc and uic and links Qt's libraries. Qt's Vulkan headers are a library of otok of their own
(`Otok/vulkan-headers/include`): a qmake project using `QVulkanInstance` adds it to `INCLUDEPATH`, as it adds the Vulkan
SDK with Qt's own installer. Another build system takes the headers and libraries of the tree and runs moc, rcc and
uic of its `libexec/` (Windows: `bin\`) itself, as it would with any Qt; Xcode and Visual Studio projects usually come
from CMake (its Xcode and Visual Studio generators) for that reason. otok's `Package.swift` and `otok.props` hold no
trees.

## Limits

Trees are built for Windows (with MSVC), Linux and macOS. Qt's recipes build Windows on x64 and macOS on Apple silicon
(`arm64`) alone: Qt runs the tools it builds while it builds, so any other architecture is a cross build, which needs
Qt's tools built for the build machine. iOS, visionOS and Android wait for the same reason, and Qt is static there. A
universal macOS tree waits too: Qt builds it in one run of both architectures, which otok's slices of one architecture
each do not give yet. A library of
products cannot depend on a tree, since its consumers would get the tree's libraries only from the tree's own CMake.

Recipes of such libraries are described in [Writing a recipe](/recipes/write/#libraries-with-their-own-installation).
