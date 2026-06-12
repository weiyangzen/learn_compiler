# Research: sources/llvm-project/offload/test/CMakeLists.txt

## Purpose
Defines offload test-suite CMake configuration, generated lit site configs, and auxiliary check targets for OpenMP offload runtime tests.

## Important APIs/Data Structures
- CMake commands/macros: `configure_lit_site_cfg`, `add_lit_testsuite`, `add_lit_testsuites`.
- Variables such as `LLVM_OFFLOAD_BINARY_DIR`, `LLVM_OFFLOAD_SOURCE_DIR`, and test compiler/runtime settings feed lit site files.

## Control Flow
CMake computes test source/binary directories, configures lit site files for main and unit suites, registers check targets, and marks some targets excluded from check-all.

## Dependencies
- CMake and LLVM lit integration.
- Generated `lit.site.cfg` templates and the offload test tree.

## Integration Points
- Provides build-system entry points for the lit tests in this work item.
- Controls how tests receive compilers, runtime paths, target triples, and enabled features.

## Risks
- Misconfigured variables can make lit substitutions point at the wrong tools or runtime.
- Targets excluded from check-all require explicit invocation.
- Configuration changes have broad test-suite blast radius.

## Test/Build Signals
CMake configure success and generated lit suites are the main build signals.
