# Research: sources/llvm-project/offload/tools/CMakeLists.txt

## Purpose
Top-level CMake entry for offload command-line tools.

## Important APIs/data structures
Defines `OFFLOAD_TOOLS_INSTALL_DIR`, helper macros `add_offload_tool` and `add_offload_tool_symlink`, and adds `deviceinfo` and `kernelreplay` subdirectories.

## Control flow
CMake configures the install directory, wraps LLVM tool helpers with the `OFFLOAD` tool group, then descends into concrete tool directories.

## Dependencies
Depends on parent CMake variables and LLVM/offload CMake helper functions.

## Integration points
Integrated during CMake configuration to create build targets, dependencies, and paths used by offload tools/tests.

## Risks
The helper macros are shared by subdirectories; changing them affects install grouping and tool registration for every offload tool.

## Test/build signals
Build configuration should include `llvm-offload-device-info` and `llvm-omp-kernel-replay` when these subdirectories are enabled.

## Source notes
This report covers only `sources/llvm-project/offload/tools/CMakeLists.txt` (14 source lines) from work item `group_006395`.
