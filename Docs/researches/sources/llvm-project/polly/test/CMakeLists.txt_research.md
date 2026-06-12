# Research: sources/llvm-project/polly/test/CMakeLists.txt

## Purpose
Configures Polly regression, unit, and isl lit test targets and wires their tool dependencies into the LLVM/CMake build. It is the test-suite entry point that decides where lit will find tools, which targets must be built first, and which compatibility targets expose Polly testing to developers.

## Important APIs/Data Structures
The important CMake constructs are `add_custom_target`, `add_dependencies`, `add_lit_testsuite`, `configure_file`, `configure_lit_site_cfg`, `find_program`, `get_filename_component`, `list`, `message`, `set_target_properties`. Key variables include `LLVM_BINARY_DIR`, `LLVM_FILECHECK`, `LLVM_LIBS_DIR`, `LLVM_NOT`, `LLVM_OPT`, `LLVM_SHLIBEXT`, `LLVM_TOOLS_DIR`, `POLLY_LIB_DIR`, `POLLY_TEST_C_COMPILER`, `POLLY_TEST_DEPS`, `POLLY_TEST_EXTRA_PATHS`. The test-facing targets declared here are `check-polly`, `check-polly-tests`, `check-polly-unittests`, `check-polly-isl`, `polly-test`.

## Control Flow
Configuration starts by setting the shared-library extension and creating `check-polly`. If Polly is built standalone, it discovers `opt`, `FileCheck`, and `not`, records their directories as extra lit paths, and depends on `LLVMPolly`; otherwise it points directly into `LLVM_TOOLS_BINARY_DIR` and adds LLVM tool targets to the dependency set. Optional branches add bundled isl and GTest dependencies, then the file configures lit site files and creates regression, unit, and isl lit suites before adding the legacy `polly-test` target.

## Dependencies
This file depends on LLVM CMake helpers such as `configure_lit_site_cfg` and `add_lit_testsuite`, LLVM tool binaries, the `LLVMPolly` plugin/library, optional clang availability, optional Polly unit tests, and optional bundled isl support.

## Integration Points
The configured `lit.site.cfg` files feed the Polly test tree, while `check-polly-tests`, `check-polly-unittests`, and `check-polly-isl` integrate with the top-level `check-polly` target. The legacy `polly-test` target is an alias-style integration point for existing workflows that still invoke the older spelling.

## Risks
Standalone and in-tree builds have different discovery paths, so missing or stale `LLVM_OPT`, `LLVM_FILECHECK`, or `LLVM_NOT` variables can make tests fail before any Polly IR is exercised. Optional dependencies also change target availability, and the format-check dependency is guarded by the delayed `LLVM_TOOL_CLANG_BUILD` cache signal.

## Test/Build Signals
Strong signals are successful CMake configuration without tool-discovery warnings, creation of `check-polly`, `check-polly-tests`, and `polly-test`, and lit execution using the generated site configs. Optional signals include `check-polly-unittests` when `POLLY_GTEST_AVAIL` is set and `check-polly-isl` when `POLLY_BUNDLED_ISL` is enabled.
