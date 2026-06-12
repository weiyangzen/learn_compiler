# Research: sources/meson/mesonbuild/dependencies/ui.py

## Purpose

`ui.py` implements dependency detection for UI and graphics-related libraries: OpenGL, GNUstep, SDL2, WxWidgets, and Vulkan. It combines direct system probing, config tools, pkg-config, CMake, and extra-framework candidates.

## Important APIs/Data Structures

- `GLDependencySystem` provides direct OpenGL probing for Darwin, Windows, and Unix-like systems.
- `GnuStepDependency` wraps `gnustep-config`, filters noisy flags, and derives GNUstep version via GNU make.
- `SDL2DependencyConfigTool` wraps `sdl2-config`.
- `WxDependency` wraps `wx-config` variants and handles modules/static flags.
- `VulkanDependencySystem` discovers Vulkan from `VULKAN_SDK`/`VK_SDK_PATH` or system headers/libraries and computes the Vulkan header version.
- Factories register `gl`, `sdl2`, and `vulkan`, while `gnustep` and `wxwidgets` register direct classes.

## Control Flow

OpenGL reports framework link args on Darwin, `-lopengl32` on Windows, or searches for `GL` plus `GL/gl.h` elsewhere. If the runtime library exists without development headers, it raises a dependency exception.

GNUstep forces Objective-C language handling, calls `gnustep-config` for Objective-C flags and GUI or base libs, filters non-flag output, and detects version by asking GNU make to print `GNUSTEP_BASE_VERSION` from GNUstep makefiles. SDL2 simply queries cflags and libs. WxWidgets forces C++, optionally checks that static configuration exists, then queries `--cxxflags` and `--libs` with requested modules.

Vulkan first validates an absolute SDK path if present. SDK mode chooses platform-specific include and lib subdirectories, especially Windows architecture-specific `Lib`, `Lib32`, `Lib-ARM64`, or `Lib-x64` paths. It validates `vulkan/vulkan.h` and the library, adds include and link args, and tags the dependency type as `vulkan_sdk`. Without SDK variables, it probes system `vulkan` library and header. When found, it computes `VK_VERSION_MAJOR/MINOR/PATCH(VK_HEADER_VERSION_COMPLETE)` through the compiler, falling back to SDK path parsing if computation fails.

## Dependencies

The module depends on compiler header/library probing, config-tool and dependency factory infrastructure, CMake and extra-framework candidates, subprocess helpers, GNU make, environment variables, machine CPU/platform data, and Meson's version comparison and logging utilities.

## Integration Points

Registered packages back `dependency('gl')`, `dependency('gnustep')`, `dependency('sdl2')`, `dependency('wxwidgets')`, and `dependency('vulkan')`. SDL2 includes pkg-config, config-tool, extra-framework, and CMake candidates. Vulkan system detection provides compile/link args directly for targets using Vulkan headers.

## Risks

OpenGL Darwin and Windows paths do not detect versions. GNUstep version detection depends on GNU make and GNUstep makefile internals. Wx static probing inspects stderr text from `wx-config`. Vulkan SDK Windows architecture mapping is manual and can reject unsupported combinations; SDK variables must be absolute. Vulkan version computation relies on header macros and compiler integer evaluation, with only heuristic fallback.

## Test/Build Signals

Signals include GL framework/system/header detection, GNUstep flag filtering and version fallback, SDL2 config-tool output, WxWidgets static and module flags, Vulkan SDK path validation on Windows and Unix, system Vulkan fallback, and computed Vulkan header versions. Build tests should compile minimal OpenGL/Vulkan/GNUstep/Wx/SDL consumers using the produced args.
