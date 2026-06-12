# Research: sources/meson/mesonbuild/dependencies/cuda.py

## Purpose
This file implements Meson's CUDA Toolkit system dependency. It locates an appropriate toolkit version, resolves target-specific include and library directories, selects requested CUDA modules, and adapts link arguments for CUDA versus non-CUDA linkers.

## Important APIs and Data Structures
`CudaDependency` inherits `SystemDependency`, supports languages `cpp`, `c`, and `cuda`, and registers itself as `packages['cuda']`. Important state includes `requested_modules`, `lib_modules`, `cuda_path`, `version`, `target_path`, `incdir`, `libdir`, and environment variable selection. Regexes parse toolkit version text, path versions, and `CUDART_VERSION` from headers.

## Control Flow
Initialization chooses a language if none is specified, validates language support, defaults requested modules to `cudart_static` unless `static: false`, detects toolkit path/version, validates absolute paths, resolves Linux target directories, adds include args when needed, chooses architecture library directory, adjusts static preference, and searches for requested libraries in the toolkit lib and stubs directories. Version detection prefers nvcc version when compiling CUDA, then environment/default paths, then path/header/version-file heuristics.

## Dependencies
The module uses `glob`, regexes, `os`, `Path`, `mesonlib`, `mlog`, `DependencyException`, `SystemDependency`, `packages`, and `LibType`. It relies on compiler `find_library()` for module resolution.

## Integration Points
The dependency integrates with Meson's compiler registry, machine information, version requirements, static preference, and library finding. CUDA language links rewrite selected modules to native nvcc driver flags such as `-cudart shared/static`, while C/C++ links use discovered library paths. Linux `cudart_static` adds `-lrt`, `-lpthread`, and `-ldl`.

## Risks
Toolkit selection can be ambiguous when multiple CUDA environment variables disagree. CUDA language mode requires toolkit version to match nvcc's major/minor version. Platform and architecture support is limited to known Windows, Linux, and macOS mappings. Library searches intentionally ignore system directories to avoid driver-provided ABI-incompatible libraries, which may surprise users with partial installs.

## Test and Build Signals
Signals include debug logs for default env var, nvcc version, search paths, target path, library directory, and module link args. Tests should cover environment-variable conflicts, version requirements, `/usr/local/cuda*` discovery, Windows `CUDA_PATH_*`, Linux target fallback for AArch64 SBSA, default runtime module selection, missing requested module errors, and nvcc link-argument rewriting.
