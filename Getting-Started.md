# Getting Started

## Requirements

- A **C++17** compiler (MSVC 2017+, GCC 8+, or Clang 7+)
- [CMake](https://cmake.org) 3.15+
- [vcpkg](https://github.com/microsoft/vcpkg) (provides the dependencies in `vcpkg.json`: `curl` and `nlohmann-json`)
- For the `Chat` features against a local model: [Ollama](https://ollama.com) with a model pulled, e.g. `ollama pull llama3.2:1b`

## Building from source (any platform)

This is the universal path. CMake builds the library and vcpkg supplies the dependencies.

```sh
git clone https://github.com/meta-legend/Network-ML-Library
cd Network-ML-Library

# Configure, pointing CMake at your vcpkg toolchain
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=%VCPKG_ROOT%/scripts/buildsystems/vcpkg.cmake

# Build the static library
cmake --build build --config Release
```

This produces a static library (`networkml`) you can link into your own project.
On Linux/macOS, drop the toolchain flag if libcurl comes from your system package
manager instead of vcpkg.

> Visual Studio users can also use **File > Open > Folder** to open the repository
> as a CMake project.

## Using it in your own CMake project

In every case you link the same target, `NetworkML::networkml`, and the include
paths and the libcurl dependency are wired up for you automatically. The
**recommended** way is the vcpkg registry: it makes Network ML behave like any
other vcpkg dependency — installed automatically, Debug/Release handled for you,
and identical on Windows, Linux, and macOS.

### vcpkg registry (recommended)

Network ML is published through its own
[vcpkg registry](https://github.com/meta-legend/vcpkg-registry), so vcpkg fetches,
builds, and installs it for you. There is **no manual install step** and nothing to
put on `CMAKE_PREFIX_PATH`.

1. Next to your `vcpkg.json`, add a `vcpkg-configuration.json` that registers the
   registry and routes the `network-ml` package to it:

   ```json
   {
     "default-registry": {
       "kind": "builtin",
       "baseline": "<your usual vcpkg baseline commit>"
     },
     "registries": [
       {
         "kind": "git",
         "repository": "https://github.com/meta-legend/vcpkg-registry",
         "baseline": "<latest commit of the registry>",
         "packages": [ "network-ml" ]
       }
     ]
   }
   ```

   Get the registry baseline with
   `git ls-remote https://github.com/meta-legend/vcpkg-registry HEAD`.

2. Add the dependency to your `vcpkg.json`:

   ```json
   { "dependencies": [ "network-ml" ] }
   ```

3. Consume it like any installed package — that is the entire CMake change:

   ```cmake
   find_package(NetworkML CONFIG REQUIRED)
   target_link_libraries(myapp PRIVATE NetworkML::networkml)
   ```

Configure with the vcpkg toolchain (`-DCMAKE_TOOLCHAIN_FILE=…/vcpkg.cmake`, or a
CMake preset) and vcpkg installs Network ML into your project's `vcpkg_installed`
tree on the fly.

### FetchContent (no vcpkg: pull from GitHub at build time)

No vcpkg and no install step — CMake downloads and builds the library as part of
your own build. Pin a release tag for reproducibility.

```cmake
include(FetchContent)
FetchContent_Declare(NetworkML
    GIT_REPOSITORY https://github.com/meta-legend/Network-ML-Library.git
    GIT_TAG v2.0.0)
FetchContent_MakeAvailable(NetworkML)

target_link_libraries(myapp PRIVATE NetworkML::networkml)
```

### find_package from a manual install

If you would rather not use the registry, install the library to a prefix yourself
and point `find_package` at it. Install **both** configurations so Debug and
Release consumers each get the matching static library:

```sh
cmake -B build -S . -G "Ninja Multi-Config" -DCMAKE_TOOLCHAIN_FILE=%VCPKG_ROOT%/scripts/buildsystems/vcpkg.cmake
cmake --build build --config Release
cmake --install build --config Release --prefix C:/libs/networkml-release
cmake --build build --config Debug
cmake --install build --config Debug   --prefix C:/libs/networkml-debug
```

Then in your project's CMakeLists.txt:

```cmake
find_package(NetworkML CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE NetworkML::networkml)
```

…and point CMake at the matching prefix per configuration with
`-DCMAKE_PREFIX_PATH=C:/libs/networkml-release` (or `-debug`).

### add_subdirectory (vendored copy)

If you keep a copy of the library inside your own repository:

```cmake
add_subdirectory(third_party/Network-ML-Library)
target_link_libraries(myapp PRIVATE NetworkML::networkml)
```

## Prebuilt binaries (Windows)

For Windows users on the matching MSVC toolset, prebuilt binaries are attached to
each [Release](https://github.com/meta-legend/Network-ML-Library/releases). The
release zip contains:

- `networkml.h` (the only header you include)
- `networkml.lib` (Release) and `networkmld.lib` (Debug)

These libraries are **self-contained**: libcurl and zlib are merged in, and the
required Windows system libraries auto-link. So you only need to:

1. Add the folder with `networkml.h` to your include paths.
2. Add the folder with the `.lib` to your library paths.
3. Link `networkml.lib` (Release) or `networkmld.lib` (Debug). That is all.

Prebuilt binaries only work for the matching compiler/toolset and configuration.
For any other setup, build from source with CMake.

## First program

```cpp
#include <iostream>
#include "networkml.h"
using namespace ML;

int main() {
    Requests req;
    Response r = req.get("https://catfact.ninja/fact");
    std::cout << "status " << r.status << ": " << r.body << "\n";
}
```
