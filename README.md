# How to Vulkan in 2026

Home of a minimalist tutorial on how to use the Vulkan graphics API in 2026. The idea is to get people started with rasterization in Vulkan using commonly supported features to make the API easier to use. This is a single page tutorial that can be done from top to bottom in a single day. I also tried to incorporate helpful tips, notes and warnings from my 10 years of experience working with Vulkan.

* 🔗 The tutorial is available at [www.howtovulkan.com](https://www.howtovulkan.com/)
* 💾 C++ source code can be found in the [in this folder](/source)
* 🎓 Tutorial text is located [in this folder](/tutorial/docs/index.md)
* 🐧 Arch Linux guide: [docs/arch-linux.md](docs/arch-linux.md)
* 🌱 [Read this](CONTRIBUTING.md) if you want to contribute

## Building the sample

The sample application's `CMakeLists.txt` lives in [`/source`](/source). It can be built either against the [LunarG Vulkan SDK](https://vulkan.lunarg.com/sdk/home) or against system packages on Linux.

From the repository root:

```bash
cmake -S source -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

Run the application from the `source` directory so the relative `assets/...` paths resolve correctly:

```bash
cd source
../build/bin/HowToVulkan
```

If you have multiple Vulkan devices, you can pass the device index on the command line:

```bash
cd source
../build/bin/HowToVulkan 0
../build/bin/HowToVulkan 1
```

## Libraries used by the sample

The tutorial text lists the following libraries, and this repository uses them as follows:

* [SDL](https://www.libsdl.org/) → system package `sdl3`
* [Volk](https://github.com/zeux/volk) → system package `volk` when available, otherwise fetched automatically during CMake configure
* [VMA](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator) → fetched automatically during CMake configure if the header is not already available
* [glm](https://github.com/g-truc/glm) → system package `glm` when available, otherwise fetched automatically during CMake configure
* [tinyobjloader](https://github.com/tinyobjloader/tinyobjloader) → vendored in [`source/external/tinyobj`](/source/external/tinyobj)
* [KTX-Software](https://github.com/KhronosGroup/KTX-Software) → vendored in [`source/external/ktx`](/source/external/ktx)
* [Slang](https://github.com/shader-slang) → required for runtime shader compilation; use the Vulkan SDK or install `shader-slang` / `shader-slang-bin` on Arch Linux

## Arch Linux

A dedicated Arch Linux setup guide is available at [docs/arch-linux.md](docs/arch-linux.md).
It covers package mapping for the libraries used by the tutorial, Vulkan driver packages, Slang installation (`shader-slang` / `shader-slang-bin`), `SLANG_ROOT`, validation layers, troubleshooting, and build/run commands.
