# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/CommandLine.hpp

## Purpose
LLVM command-line parser specialization for selecting math conformance test configurations.

## Important APIs/data structures
Defines `llvm::cl::TestConfigsArg` and `llvm::cl::parser<TestConfigsArg>` with modes for default, all, and explicit provider/platform lists.

## Control flow
Parser accepts `all` or comma-separated `provider:platform` entries, validates entries against `mathtest::getAllTestConfigs`, stores explicit selections, and prints option metadata.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Parsing is strict and tied to known `TestConfig` values; new provider/platform pairs must be added to `TestConfig.cpp` before command-line selection works.

## Test/build signals
Used by `--test-configs`; invalid selections should produce LLVM command-line parse errors before tests run.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/CommandLine.hpp` (101 source lines) from work item `group_006395`.
