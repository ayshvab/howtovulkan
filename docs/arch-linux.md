# Arch Linux setup

This repository can be built on Arch Linux without the LunarG Vulkan SDK.

The CMake setup in [`../source`](../source) will:

* use system SDL3, Volk and glm when they are available
* fetch Vulkan Memory Allocator (VMA) automatically if its headers are not available
* still require [Slang](https://github.com/shader-slang) for runtime shader compilation

If you prefer, the LunarG Vulkan SDK still works too.

## Library mapping

The tutorial/article lists these libraries, and on Arch they map to this repository like so:

* [SDL](https://www.libsdl.org/) → `sdl3`
* [Volk](https://github.com/zeux/volk) → `volk` (recommended, but CMake can also fetch it)
* [Vulkan Memory Allocator](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator) → auto-fetched by CMake if not already available
* [glm](https://github.com/g-truc/glm) → `glm` (recommended, but CMake can also fetch it)
* [tinyobjloader](https://github.com/tinyobjloader/tinyobjloader) → vendored in [`../source/external/tinyobj`](../source/external/tinyobj)
* [KTX-Software](https://github.com/KhronosGroup/KTX-Software) → vendored in [`../source/external/ktx`](../source/external/ktx)
* [Slang](https://github.com/shader-slang) → install `shader-slang` or `shader-slang-bin` from the AUR, or use the LunarG Vulkan SDK

## Install packages

Install the base tools, Vulkan tools, and the recommended packages that match the tutorial libraries:

```bash
sudo pacman -S --needed \
  base-devel git cmake ninja \
  sdl3 volk glm \
  vulkan-icd-loader vulkan-tools vulkan-validation-layers vulkan-extra-tools
```

Optional but useful:

```bash
sudo pacman -S --needed renderdoc
```

## Install the Vulkan driver for your GPU

Pick the package for your hardware:

```bash
# Intel
sudo pacman -S --needed vulkan-intel

# AMD
sudo pacman -S --needed vulkan-radeon

# NVIDIA
sudo pacman -S --needed nvidia-utils
```

Quick sanity check:

```bash
vulkaninfo --summary
```

If that fails, fix your Vulkan driver/runtime first before building the sample.

## Install Slang

Use an AUR package such as:

```bash
yay -S --needed shader-slang
```

or:

```bash
yay -S --needed shader-slang-bin
```

> [!NOTE]
> Do not install Arch's `slang` package for this project. That package is the unrelated S-Lang interpreter, not shader-slang.

If Slang is installed in a non-standard prefix, pass it to CMake with `SLANG_ROOT`.
For the `shader-slang-bin` AUR package that is usually:

```bash
-DSLANG_ROOT=/opt/shader-slang-bin
```

## Build

From the repository root:

```bash
cmake -S source -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

If Slang is installed in a custom location:

```bash
cmake -S source -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSLANG_ROOT=/opt/shader-slang-bin
cmake --build build -j
```

## Run

Run the application from the [`source`](../source) directory so the relative `assets/...` paths resolve correctly:

```bash
cd source
../build/bin/HowToVulkan
```

If you have multiple Vulkan-capable devices, you can pass a device index:

```bash
cd source
../build/bin/HowToVulkan 0
../build/bin/HowToVulkan 1
```

## Validation layers and tools

Useful commands while developing:

```bash
vkconfig
```

Run the sample with validation layers enabled:

```bash
cd source
VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation ../build/bin/HowToVulkan
```

Optional GPU debugging tool:

```bash
renderdoc
```

## Troubleshooting

### Slang not found

If CMake reports that Shader Slang was not found:

* make sure you installed `shader-slang` or `shader-slang-bin`, not `slang`
* if it is in a custom prefix, pass `-DSLANG_ROOT=/path/to/install`
* delete the existing `build` directory and reconfigure if CMake cached old paths

### Missing headers after installing packages

If you installed packages after an earlier failed configure, clear the build directory and re-run CMake:

```bash
rm -rf build
cmake -S source -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
```

### The app starts but assets fail to load

Run it from the [`source`](../source) directory. The sample loads files like `assets/shader.slang` and `assets/suzanne.obj` using relative paths.
