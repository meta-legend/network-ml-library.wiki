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

There are three common ways to consume the library from another CMake project. In
every case you link the same target, `NetworkML::networkml`, and the include paths
and the libcurl dependency are wired up for you automatically.

### FetchContent (simplest: pull from GitHub at build time)

No separate install step. CMake downloads and builds the library as part of your
own build.

```cmake
include(FetchContent)
FetchContent_Declare(NetworkML
    GIT_REPOSITORY https://github.com/meta-legend/Network-ML-Library.git
    GIT_TAG main)
FetchContent_MakeAvailable(NetworkML)

target_link_libraries(myapp PRIVATE NetworkML::networkml)
```

### find_package (install once, reuse everywhere)

Install the library to a prefix, then any project can find it with
`find_package`. First install it:

```sh
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=%VCPKG_ROOT%/scripts/buildsystems/vcpkg.cmake
cmake --build build --config Release
cmake --install build --prefix C:/libs/networkml
```

Then, in your project's CMakeLists.txt:

```cmake
find_package(NetworkML REQUIRED)
target_link_libraries(myapp PRIVATE NetworkML::networkml)
```

Point CMake at the install location when you configure your project:
`-DCMAKE_PREFIX_PATH=C:/libs/networkml`.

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
