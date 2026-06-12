# Research: sources/meson/mesonbuild/modules/cuda.py

## Purpose

`cuda.py` implements Meson's unstable CUDA helper module. It reports minimum NVIDIA driver versions for CUDA toolkit versions and computes NVCC `-gencode` flags or readable architecture names from toolkit version, requested architectures, and detected GPU compute capabilities.

## Important APIs and Data Structures

- `_CudaVersion` maps a CUDA toolkit version threshold to Windows and Linux minimum driver versions.
- `_DRIVER_TABLE_VERSION` is the ordered lookup table for `min_driver_version()`.
- `CudaModule` registers `min_driver_version`, `nvcc_arch_flags`, and `nvcc_arch_readable`.
- `DETECTED_KW` accepts optional detected architecture lists.
- `_nvcc_arch_flags()` owns architecture families, version bounds, codename mappings, PTX handling, and final flag generation.

## Control Flow

`min_driver_version()` validates a single string argument and scans `_DRIVER_TABLE_VERSION` until a version threshold matches for the host system. `nvcc_arch_flags()` and `nvcc_arch_readable()` share `_validate_nvcc_arch_args()`, which accepts either a CUDA version string or `CudaCompiler`, flattens architecture strings split by whitespace/comma/semicolon, validates special values (`All`, `Common`, `Auto`), and derives detected capabilities from the compiler when available.

`_nvcc_arch_flags()` builds known/common/all architecture lists according to CUDA version ranges, applies low/high support limits, resolves `All`, `Common`, or `Auto`, expands codenames like `Ampere`, `Lovelace`, or `Blackwell`, handles `+PTX`, filters unsupported versions, and returns both NVCC flag pairs and readable `sm_*`/`compute_*` names.

## Dependencies

The module depends on `CudaCompiler` for detected compute capability and toolkit version, Meson `version_compare()` semantics, argument decorators, and standard regex parsing. It uses Meson `InvalidArguments` for user-facing validation failures.

## Integration Points

Meson build files can call the module to populate CUDA compiler arguments in project options or target arguments. Passing a `CudaCompiler` integrates with compiler detection so `Auto` can use `detected_cc`. Host machine system selection affects driver version output.

## Risks

The driver and architecture tables are time-sensitive and must be updated as NVIDIA releases toolkits. Version-bound logic is dense and easy to regress around CUDA transitions such as dropped Fermi/Kepler support, Ampere split support, and Blackwell handling. Sorting architecture strings lexicographically may be surprising if future formats change. Unknown codenames or invalid special-value combinations fail at configure time.

## Test and Build Signals

Tests should cover `min_driver_version()` for table boundaries and unknown older versions, flag generation for `Auto`, `Common`, `All`, numeric architectures, codenames, `+PTX`, and detected capability saturation. Boundary tests around CUDA 11.0, 11.1, 11.8, 12.0, 12.8, 12.9, and 13.0 are especially valuable.
