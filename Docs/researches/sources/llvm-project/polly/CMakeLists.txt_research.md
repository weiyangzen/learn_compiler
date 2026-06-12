# Research: sources/llvm-project/polly/CMakeLists.txt

## Purpose
Top-level CMake entry for Polly. It supports both standalone and in-tree builds, configures include paths, compiler flags, ISL selection, installation, subdirectories, generated config headers, and formatting targets.

## Important APIs/data structures
Key CMake variables/options include `POLLY_STANDALONE_BUILD`, `LLVM_SOURCE_ROOT`, `POLLY_GTEST_AVAIL`, `POLLY_BUNDLED_ISL`, `ISL_TARGET`, `LLVM_POLLY_LINK_INTO_TOOLS`, `POLLY_SOURCE_DIR`, and `POLLY_BINARY_DIR`. It includes `polly_macros`, `HandleLLVMOptions`, and `AddLLVM` as appropriate.

## Control flow
The file detects standalone mode when `LLVM_MAIN_SRC_DIR` is absent, finds LLVM, applies LLVM definitions, configures GTest availability, selects bundled or external ISL, installs headers, sets link-into-tools defaults, adds Polly subdirectories, and generates `include/polly/Config/config.h`. It then creates `polly-check-format` and `polly-update-format` targets over non-external sources.

## Dependencies
Depends on LLVM CMake packages, GNU install dirs, LLVM common CMake utilities, ISL or bundled PollyISL, and subdirectories `docs`, `lib`, `test`, `unittests`, and `cmake`.

## Integration points
Controls how Polly is built as an LLVM project, standalone project, pass plugin, or statically linked component.

## Risks
Build-mode conditionals can diverge between standalone and in-tree builds. ISL include/library selection and PIC settings affect linkability.

## Test/build signals
Successful configure/build should produce Polly libraries, tests, optional unit tests, generated config headers, and format-check targets.
