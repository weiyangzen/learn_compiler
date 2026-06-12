# Research: sources/llvm-project/offload/tools/kernelreplay/llvm-omp-kernel-replay.cpp

## Purpose
Command-line tool that replays a kernel captured by libomptarget record/replay and optionally verifies replayed device memory against the recorded output.

## Important APIs/data structures
Uses LLVM command-line/JSON/memory-buffer support, libomptarget C APIs `__tgt_register_lib`, `__tgt_activate_record_replay`, and `__tgt_target_kernel_replay`, plus `__tgt_bin_desc`, `__tgt_device_image`, and offload entry records.

## Control flow
Parse options, read the JSON descriptor, validate launch limits and overrides, load `.globals`, construct offload entries, load `.image`, register the image, activate replay, load `.record_input`, call replay for each repetition, and compare `.record_output` when `--verify` is set.

## Dependencies
Depends on LLVM Support, libomptarget headers/runtime, OpenMP runtime libraries, and recorder-generated JSON/image/global/input/output files.

## Integration points
Integrated into the offload tools build and libomptarget record/replay workflow.

## Risks
The JSON schema and sidecar filenames are tightly coupled to libomptarget recorder output. Pointer values are reconstructed from integers, globals are parsed from a binary format, and override validation depends on recorded min/max limits.

## Test/build signals
Built by kernelreplay CMake and exercised by `record-replay-*.cpp` lit tests with `--verify`, launch-shape overrides, multiple records, and global-variable replay.

## Source notes
This report covers only `sources/llvm-project/offload/tools/kernelreplay/llvm-omp-kernel-replay.cpp` (371 source lines) from work item `group_006395`.
