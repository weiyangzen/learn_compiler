# Research: sources/meson/mesonbuild/cmake/common.py

## Purpose

`common.py` provides shared CMake integration primitives for Meson. It maps Meson backends and languages to CMake names, sanitizes user-provided CMake definitions, models CMake file-API codemodel data, and stores per-target option overrides used when translated CMake targets are emitted as Meson AST.

## Important APIs/Data Structures

- `language_map` maps Meson language ids such as `c`, `cpp`, `nasm`, and `fortran` to CMake language identifiers.
- `backend_generator_map` maps Meson backend names to CMake generator names.
- `blacklist_cmake_defs` lists CMake variables Meson owns and refuses to accept from user defines.
- `cmake_is_debug(env)` computes debug mode from `buildtype`, `debug`, and `b_vscrt`.
- `CMakeException` is the CMake-specific Meson exception type.
- `CMakeBuildFile`, `CMakeInclude`, `CMakeFileGroup`, `CMakeTarget`, `CMakeProject`, and `CMakeConfiguration` normalize CMake file-API dictionaries into Python objects.
- `SingleTargetOptions` and `TargetOptions` carry global and per-target override options, compile args, link args, and install-policy overrides.

## Control Flow

Generator selection starts with `cmake_get_generator_args(env)`, which reads Meson's backend option, calls the cached `_cmake_get_generator_args()`, and adds `CMAKE_MAKE_PROGRAM` for Ninja when `detect_ninja()` finds one.

User CMake definitions flow through `cmake_defines_to_args()` or the legacy `check_cmake_args()`. Both reject blacklisted variables with warnings, then return CMake command-line `-D` arguments.

File-API data is converted bottom-up. `CMakeFileGroup` parses compile flags, defines, include paths, source paths, generated state, and language. `CMakeTarget` gathers artifacts, directories, link flags, libraries, install data, type, and file groups. `CMakeProject` and `CMakeConfiguration` aggregate targets into project/configuration trees.

Target option overrides are layered by `TargetOptions`: global options are applied first, then target-specific options override or append to the result.

## Dependencies

- `mesonlib.MesonException` for error reporting.
- `options.OptionKey` for backend and build option lookup.
- `tooldetect.detect_ninja()` to locate Ninja for CMake's Ninja generator.
- `mlog` for warnings and debug logging.
- `pathlib.Path`, `functools.lru_cache`, and typing helpers.

## Integration Points

- `fileapi.py` constructs the CMake codemodel classes from CMake file-API JSON.
- `interpreter.py` consumes `CMakeTarget`, `CMakeConfiguration`, language mappings, generator args, and option overrides while translating CMake projects.
- `toolchain.py` uses `language_map` and generator arguments when generating compiler-state probes.
- Dependency and subproject setup code uses `cmake_defines_to_args()` and `check_cmake_args()` to sanitize user input.

## Risks

- `_flags_to_list()` implements a small shell-like parser and may not exactly match CMake or platform quoting behavior for unusual flags.
- Blacklisted definitions are silently ignored after warnings, which can surprise users who expect direct CMake control.
- `CMakeTarget.install_paths` is deduplicated with `set()`, so order is not stable.
- `CMakeFileGroup.defines` is annotated as `str` but may hold list-like file-API data from callers, so consumers must tolerate the real shape.
- Generator mapping must stay current with Meson backend names and new Visual Studio releases.

## Test/Build Signals

- CMake subproject configuration should show the expected generator in CMake command lines.
- Warnings should appear when users pass blacklisted `-D` values such as `CMAKE_TOOLCHAIN_FILE`.
- File-API conversion can be validated by loading a CMake project and checking logged target fields, includes, flags, and sources.
- Target option behavior is visible in generated Meson AST through `override_options`, language args, link args, and `install`.
