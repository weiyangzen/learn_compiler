# Research: sources/meson/mesonbuild/cmake/toolchain.py

## Purpose

`toolchain.py` generates CMake toolchain and cache files from Meson's machine configuration. It maps Meson compilers, sysroot, machine properties, CMake variables, preload files, and optional compiler-state caching into files that CMake can consume for subprojects and dependencies.

## Important APIs/Data Structures

- `CMakeExecScope` distinguishes subproject and dependency CMake execution.
- `CMakeToolchain` owns generated paths:
  - `CMakeMesonToolchainFile.cmake`
  - `CMakeCache.txt`
- `write()` writes the toolchain and cache files and exposes the toolchain path to CI logs.
- `get_cmake_args()` returns `-DCMAKE_TOOLCHAIN_FILE=...` and optional `-DMESON_PRELOAD_FILE=...`.
- `get_defaults()` maps Meson machine/compiler state to CMake variables.
- `generate()` and `generate_cache()` render CMake syntax.
- `update_cmake_compiler_state()` runs a temporary CMake project to cache compiler state when compiler tests are skipped.

## Control Flow

Construction captures environment machine info, properties, compilers, CMake variables, and CMake cache state. It computes defaults, overlays user CMake variables, and decides whether to skip CMake compiler tests based on machine-file properties and execution scope.

`generate()` optionally includes the preload file, normalizes backslashes, emits cached compiler-state variables when skipping checks, emits Meson-derived variables, and includes a user-supplied CMake toolchain file if configured.

`get_defaults()` fills system name/processor for cross builds, pointer size, sysroot, MSVC debug info format, compiler launcher/compiler variables, clang-cl linker, and Objective-C clang compatibility flags.

If skip-check state is incomplete, `update_cmake_compiler_state()` creates a temporary CMake project, runs CMake with trace args and a temporary toolchain file, parses the trace, and stores language compiler variables in Meson's CMake cache state.

## Dependencies

- `CMakeTraceParser` for compiler-state trace extraction.
- `CMakeSkipCompilerTest` and machine-file CMake properties.
- `language_map` and `cmake_get_generator_args()` from `common.py`.
- Meson environment, compiler objects, machine info, CMake variable/cache state, and `mlog`.
- `Path`, `Enum`, `dedent`, `shutil.which`, and `os.path`.

## Integration Points

- `interpreter.py` creates `CMakeToolchain` during CMake subproject configuration.
- CMake dependency resolution can use the same toolchain generation with `CMakeExecScope.DEPENDENCY`.
- Generated `MESON_PRELOAD_FILE` links the toolchain to `preload.cmake` and trace-parser delayed-call behavior.
- Meson's coredata CMake cache stores compiler variables for reuse across CMake invocations.

## Risks

- Compiler command mapping must distinguish launchers from compiler arguments; `is_cmdline_option()` contains tool-specific logic, including Zig subcommands.
- Skipping compiler tests relies on cached CMake state being complete and correct.
- `generate()` mutates `self.variables` while escaping backslashes, so repeated calls operate on already-normalized data.
- Cross-system-name mapping is best effort and can be wrong for less common platforms.
- Temporary compiler-state probing failures only warn and can leave incomplete cache state.

## Test/Build Signals

- Generated toolchain files should appear in the CMake build directory and be included in CI logs.
- Cross builds should include `CMAKE_SYSTEM_NAME`, `CMAKE_SYSTEM_PROCESSOR`, `CMAKE_SIZEOF_VOID_P`, and optional `CMAKE_SYSROOT`.
- Compiler variables such as `CMAKE_C_COMPILER` and `CMAKE_CXX_COMPILER` should match Meson's detected compilers.
- When compiler tests are skipped, `CMakeCache.txt` should contain cached compiler state entries.
