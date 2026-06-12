# Research: sources/llvm-project/polly/lib/External/CMakeLists.txt

## Purpose
This CMake file configures and builds Polly's bundled external dependencies, primarily the embedded isl library and its imath multiprecision backend.

## Important APIs/data structures
Important CMake variables and targets include `POLLY_BUNDLED_ISL`, `ISL_SOURCE_DIR`, `ISL_BINARY_DIR`, `ISL_GIT_HEAD_ID`, `USE_GMP_FOR_MP`, `USE_IMATH_FOR_MP`, `USE_SMALL_INT_OPT`, `ISL_FILES`, `PollyISL`, and `polly-isl-test`. Helper functions `check_c_source_compiles_numeric` and `check_c_type_exists` normalize feature probes.

## Control flow
When bundled isl is enabled, the script determines the isl revision, sets imath/small-int options, probes compiler and libc features such as `ffs`, case-insensitive string compare, `snprintf`, and `stdint` availability, writes generated headers, configures isl source-directory metadata, adds include paths, enumerates all isl/imath C sources, builds `PollyISL`, optionally installs headers, builds `polly-isl-test`, sets C99, and disables warnings for upstream code.

## Dependencies
It depends on LLVM/Polly CMake functions, C compiler feature checks, bundled isl/imath sources, generated config templates, and LLVMSupport for the test executable.

## Integration points
The `PollyISL` library supplies the isl APIs used throughout Polly analysis and code generation. Header installation exposes bundled isl headers under the Polly install include tree.

## Risks
Feature probes are platform-sensitive, and missing replacement functions cause fatal configuration errors. Warning suppression can hide upstream issues. The source list must stay in sync with the imported isl release. Generated headers use `configure_file`, so path or binary-dir mistakes can break includes.

## Test/build signals
Signals include successful CMake configure with `POLLY_BUNDLED_ISL`, compilation of `PollyISL`, `polly-isl-test`, installation header layout, and platform coverage for MSVC and non-MSVC warning flags.
