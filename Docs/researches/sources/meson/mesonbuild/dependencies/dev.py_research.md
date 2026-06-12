# Research: sources/meson/mesonbuild/dependencies/dev.py

## Purpose

`dev.py` implements Meson's discovery logic for developer-oriented dependencies: GTest, GMock, LLVM, Valgrind, zlib, JNI/JDK, and the Windows DIA SDK. It registers these implementations in `packages` so `dependency()` can choose pkg-config, CMake, config-tool, or direct system probing candidates.

## Important APIs/Data Structures

- `get_shared_library_suffix()` maps a Meson machine to `.dll`, `.dylib`, or `.so` for LLVM shared-library fallback logic.
- `GTestDependencySystem` and `GMockDependencySystem` find prebuilt libraries or fall back to building upstream source files from system source directories.
- `LLVMDependencyConfigTool` wraps `llvm-config`, tracks provided/required modules, filters compile/link flags, and handles old and new LLVM link modes.
- `LLVMDependencyCMake` wraps CMake's LLVM package with Meson-specific module mapping through trace variables.
- `ZlibSystemDependency`, `JNISystemDependency`, `JDKSystemDependency`, and `DiaSDKSystemDependency` provide direct system probing when no generic metadata file is sufficient.
- `packages[...]` assignments expose factories for `llvm`, `gtest`, `gmock`, `zlib`, `jni`, `jdk`, `diasdk`, and `valgrind`.

## Control Flow

GTest and GMock start by forcing C++ language handling and adding a threads subdependency. They first ask the C-like compiler for prebuilt libraries, then search well-known `/usr/src` source layouts and expose `.cc` files as dependency sources when no library is present.

LLVM config-tool detection builds a list of possible `llvm-config` executable names, asks for components, checks required and optional module availability, strips noisy compile flags, chooses link handling based on version, and adds thread flags. LLVM >= 3.9 uses `--shared-mode` and either `--libs --ldflags` or manual dylib reconstruction when `llvm-config` reports unusable shared linking. Older LLVM versions use static flags directly or scan `--libdir` for `libLLVM-<version>`.

The CMake LLVM implementation first verifies that C and C++ compilers are enabled, then uses a custom `CMakeListsLLVM.txt`, passes required/optional module lists and allowed LLVM package names, imports include definitions from CMake trace variables, and maps CMake targets back to LLVM module names.

zlib uses platform shortcuts for Apple Clang on Darwin, BSDs, and Android, otherwise probes headers and `z`/`zlib` libraries. JNI locates or infers `JAVA_HOME`, adds platform include directories, optionally links `jvm` and `jawt`, and maps Meson CPU names to JDK directory names. DIA SDK only accepts Microsoft-compatible compilers, derives the target DIA subdirectory from host CPU, then validates includes, `diaguids.lib`, and exactly one `msdia*.dll`.

## Dependencies

The module depends on Meson's dependency base classes, CMake/config-tool/pkg-config backends, compiler probing APIs, machine information, option state, `threads_factory`, LLVM tool-name helpers, and filesystem/environment inspection. JNI additionally relies on Java compiler detection and `java_home` machine properties. DIA SDK relies on Visual Studio environment variables.

## Integration Points

The final `packages` registrations are consumed by Meson's dependency resolver. GTest/GMock can return extra source files that targets compile directly. LLVM integrates with both `llvm-config` and CMake traces and feeds module status into dependency logs. JNI/JDK integrates with machine files through `java_home`, while DIA exposes a `dll` variable through `get_variable(system='dll')` for consumers that need the runtime DLL path.

## Risks

LLVM link flag behavior is version- and distribution-sensitive; manual shared-library reconstruction can pick the first sorted `libLLVM*` match and may miss unusual packaging. GTest/GMock source-directory fallback assumes distro source layouts and may not honor sysroot uniformly for GMock. JNI path inference can choose the wrong Java installation unless `java_home` is explicit, and platform include mapping must be kept current. DIA SDK discovery depends on `VSInstallDir` and DLL filename conventions. Several probes mutate `kwargs` in place to force language handling.

## Test/Build Signals

Useful signals include dependency lookup tests for prebuilt and source GTest/GMock, LLVM config-tool and CMake paths with required and optional modules, old/new LLVM static and shared modes, zlib system lookup on MSVC and Unix compilers, JNI with and without `jvm`/`awt` modules, and DIA SDK lookup under Visual Studio environments. Build failures usually surface as missing compile arguments, unresolved LLVM components, absent Java headers, or invalid SDK paths.
