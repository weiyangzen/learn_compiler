# Research: sources/llvm-project/polly/include/polly/Config/config.h.cmake

## Purpose
Template for Polly's generated configuration header.

## Important APIs/data structures
Defines only the include guard `POLLY_CONFIG_H`. There are no configured macros in the current file content.

## Control flow
No executable control flow. The top-level CMake file uses `configure_file` to copy/configure this template into `${POLLY_BINARY_DIR}/include/polly/Config/config.h`.

## Dependencies
Depends on CMake configuration in `polly/CMakeLists.txt` for generation and installation.

## Integration points
Provides a stable include path for Polly code that expects `polly/Config/config.h`, even when no configuration macros are emitted.

## Risks
If future configuration macros are added, they must be mirrored in build/install include handling. Currently the empty header can mask missing expected macros if callers assume definitions exist.

## Test/build signals
Successful CMake configure should generate the concrete header. Compilation of files including `polly/Config/config.h` validates the include path.
