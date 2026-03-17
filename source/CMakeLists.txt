# Copyright (c) 2025-2026, Sascha Willems
# SPDX-License-Identifier: MIT

cmake_minimum_required(VERSION 3.20 FATAL_ERROR)
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/cmake")
include(FetchContent)
set(NAME HowToVulkan)
project(${NAME})

if (IS_DIRECTORY $ENV{VULKAN_SDK})
    set(HAS_VULKAN_SDK ON)
    message(STATUS "Found Vulkan SDK in $ENV{VULKAN_SDK}")
else()
    set(HAS_VULKAN_SDK OFF)
    message(STATUS "VULKAN_SDK not set, looking for system packages instead")
endif()

set(SLANG_ROOT "" CACHE PATH "Root directory of a shader-slang install (e.g. /opt/shader-slang-bin or a Vulkan SDK)")

find_package(Vulkan REQUIRED)

set(COMMON_INCLUDE_DIRS
    ${CMAKE_CURRENT_SOURCE_DIR}/external/tinyobj
    ${CMAKE_CURRENT_SOURCE_DIR}/external/ktx/include
    ${CMAKE_CURRENT_SOURCE_DIR}/external/ktx/other_include)

if (HAS_VULKAN_SDK)
    list(APPEND COMMON_INCLUDE_DIRS $ENV{VULKAN_SDK}/include)
endif()

find_path(SDL_INCLUDE_DIR
    NAMES SDL3/SDL.h
    HINTS "$ENV{VULKAN_SDK}/include")
find_library(SDL_LIBRARY
    NAMES SDL3
    HINTS "$ENV{VULKAN_SDK}/lib")
if (NOT SDL_INCLUDE_DIR)
    find_path(SDL_INCLUDE_DIR NAMES SDL3/SDL.h REQUIRED)
endif()
if (NOT SDL_LIBRARY)
    find_library(SDL_LIBRARY NAMES SDL3 REQUIRED)
endif()
list(APPEND COMMON_INCLUDE_DIRS ${SDL_INCLUDE_DIR})

find_path(VOLK_INCLUDE_DIR
    NAMES volk/volk.h volk.h
    HINTS "$ENV{VULKAN_SDK}/include")
if (VOLK_INCLUDE_DIR)
    list(APPEND COMMON_INCLUDE_DIRS ${VOLK_INCLUDE_DIR})
else()
    message(STATUS "Volk headers not found, fetching from GitHub")
    FetchContent_Declare(volk
        GIT_REPOSITORY https://github.com/zeux/volk.git
        GIT_TAG vulkan-sdk-1.4.341.0
        GIT_SHALLOW ON
        EXCLUDE_FROM_ALL)
    FetchContent_MakeAvailable(volk)
    list(APPEND COMMON_INCLUDE_DIRS ${volk_SOURCE_DIR})
endif()

find_path(GLM_INCLUDE_DIR
    NAMES glm/glm.hpp
    HINTS "$ENV{VULKAN_SDK}/include")
if (GLM_INCLUDE_DIR)
    list(APPEND COMMON_INCLUDE_DIRS ${GLM_INCLUDE_DIR})
else()
    FetchContent_Declare(GLM
        GIT_REPOSITORY https://github.com/g-truc/glm
        GIT_TAG 1.0
        GIT_SHALLOW ON
        EXCLUDE_FROM_ALL
        SYSTEM)
    FetchContent_MakeAvailable(GLM)
endif()

find_path(VMA_INCLUDE_DIR
    NAMES vma/vk_mem_alloc.h vk_mem_alloc.h
    HINTS "$ENV{VULKAN_SDK}/include")
if (VMA_INCLUDE_DIR)
    list(APPEND COMMON_INCLUDE_DIRS ${VMA_INCLUDE_DIR})
else()
    message(STATUS "Vulkan Memory Allocator headers not found, fetching from GitHub")
    FetchContent_Declare(vma
        GIT_REPOSITORY https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator.git
        GIT_TAG v3.3.0
        GIT_SHALLOW ON
        EXCLUDE_FROM_ALL)
    FetchContent_MakeAvailable(vma)
    list(APPEND COMMON_INCLUDE_DIRS ${vma_SOURCE_DIR}/include)
endif()

set(SLANG_INCLUDE_HINTS)
set(SLANG_LIBRARY_HINTS)
if (HAS_VULKAN_SDK)
    list(APPEND SLANG_INCLUDE_HINTS "$ENV{VULKAN_SDK}/include")
    list(APPEND SLANG_LIBRARY_HINTS "$ENV{VULKAN_SDK}/lib")
endif()
if (SLANG_ROOT)
    list(APPEND SLANG_INCLUDE_HINTS "${SLANG_ROOT}/include")
    list(APPEND SLANG_LIBRARY_HINTS "${SLANG_ROOT}/lib")
endif()
if (IS_DIRECTORY "/opt/shader-slang-bin")
    list(APPEND SLANG_INCLUDE_HINTS "/opt/shader-slang-bin/include")
    list(APPEND SLANG_LIBRARY_HINTS "/opt/shader-slang-bin/lib")
endif()

set(SLANG_INCLUDE_DIR)
if (SLANG_ROOT)
    find_path(SLANG_INCLUDE_DIR
        NAMES shader-slang/slang.h slang/slang.h slang.h
        HINTS "${SLANG_ROOT}/include"
        NO_DEFAULT_PATH)
endif()
if (NOT SLANG_INCLUDE_DIR)
    find_path(SLANG_INCLUDE_DIR
        NAMES shader-slang/slang.h slang/slang.h
        HINTS ${SLANG_INCLUDE_HINTS})
endif()

if (SLANG_INCLUDE_DIR AND EXISTS "${SLANG_INCLUDE_DIR}/shader-slang/slang.h")
    find_library(SLANG_LIBRARY NAMES slang-compiler HINTS ${SLANG_LIBRARY_HINTS})
    if (NOT SLANG_LIBRARY AND IS_DIRECTORY "/opt/shader-slang-bin/lib")
        find_library(SLANG_LIBRARY NAMES slang HINTS "/opt/shader-slang-bin/lib")
    endif()
elseif (SLANG_INCLUDE_DIR AND EXISTS "${SLANG_INCLUDE_DIR}/slang/slang.h")
    find_library(SLANG_LIBRARY NAMES slang slang-compiler HINTS ${SLANG_LIBRARY_HINTS})
elseif (SLANG_INCLUDE_DIR AND EXISTS "${SLANG_INCLUDE_DIR}/slang.h")
    find_library(SLANG_LIBRARY NAMES slang-compiler slang HINTS ${SLANG_LIBRARY_HINTS} NO_DEFAULT_PATH)
endif()

if (NOT SLANG_INCLUDE_DIR OR NOT SLANG_LIBRARY)
    message(FATAL_ERROR
        "Shader Slang not found. Install the LunarG Vulkan SDK, or install Arch/AUR package 'shader-slang' (or 'shader-slang-bin'). If installed in a custom location, pass -DSLANG_ROOT=/path/to/install.")
endif()
list(APPEND COMMON_INCLUDE_DIRS ${SLANG_INCLUDE_DIR})

set(KTX_DIR ${CMAKE_CURRENT_SOURCE_DIR}/external/ktx)
set(KTX_SOURCES
    ${KTX_DIR}/lib/texture.c
    ${KTX_DIR}/lib/hashlist.c
    ${KTX_DIR}/lib/checkheader.c
    ${KTX_DIR}/lib/swap.c
    ${KTX_DIR}/lib/memstream.c
    ${KTX_DIR}/lib/filestream.c
    ${KTX_DIR}/lib/vkloader.c)
add_library(ktx STATIC ${KTX_SOURCES})
target_include_directories(ktx PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/external/ktx/include
    ${CMAKE_CURRENT_SOURCE_DIR}/external/ktx/other_include)
target_link_libraries(ktx PUBLIC Vulkan::Vulkan)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin/")

get_filename_component(SLANG_LIBRARY_DIR "${SLANG_LIBRARY}" DIRECTORY)

add_executable(${NAME} main.cpp assets/shader.slang)
target_include_directories(${NAME} PRIVATE ${COMMON_INCLUDE_DIRS})
target_compile_definitions(${NAME} PRIVATE VK_NO_PROTOTYPES NOMINMAX _USE_MATH_DEFINES)
if (WIN32)
    target_compile_definitions(${NAME} PRIVATE _CRT_SECURE_NO_WARNINGS)
endif()
if (MSVC)
    target_compile_options(${NAME} PRIVATE /EHsc)
endif()
set_target_properties(${NAME} PROPERTIES DEBUGGER_WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
target_compile_features(${NAME} PRIVATE cxx_std_20)
target_link_libraries(${NAME} PRIVATE ${SDL_LIBRARY} ktx ${SLANG_LIBRARY})
if (NOT WIN32 AND NOT APPLE)
    set_target_properties(${NAME} PROPERTIES BUILD_RPATH "${SLANG_LIBRARY_DIR}")
endif()
if (TARGET glm::glm-header-only)
    target_link_libraries(${NAME} PRIVATE glm::glm-header-only)
elseif (TARGET glm::glm)
    target_link_libraries(${NAME} PRIVATE glm::glm)
endif()
