# Research: sources/llvm-project/offload/unittests/Conformance/CMakeLists.txt

## Purpose
CMake entry point for the math conformance test suite.

## Important APIs/data structures
Creates `offload.conformance`, sets `PLUGINS_TEST_COMMON` to `MathTest`, and adds `device_code`, `lib`, and `tests` subdirectories.

## Control flow
Defines the aggregate conformance target, establishes the shared support library name, then configures device binaries, host support library, and individual tests.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated during CMake configuration to create build targets, dependencies, and paths used by offload tools/tests.

## Risks
Subdirectories rely on `PLUGINS_TEST_COMMON`; changing it requires updating library target names and dependencies.

## Test/build signals
Build graph should contain `offload.conformance` and per-test `offload.conformance.<name>` targets after subdirectories configure.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/CMakeLists.txt` (7 source lines) from work item `group_006395`.
