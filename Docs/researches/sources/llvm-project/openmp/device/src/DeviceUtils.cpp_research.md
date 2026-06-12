# Research: sources/llvm-project/openmp/device/src/DeviceUtils.cpp

## Purpose
This file implements concrete GPU utility helpers declared in `DeviceUtils.h`, especially packing, lane shuffle, ballot, and shared-memory pointer checks.

## Important APIs/Data Structures
Implemented functions include `utils::pack`, `utils::unpack`, `utils::shuffle`, `utils::shuffleDown` for 32- and 64-bit values, `utils::ballotSync`, `utils::isSharedMemPtr`, and C ABI `__kmpc_shuffle_int32/__kmpc_shuffle_int64`.

## Control Flow
Packing/unpacking manipulate 32-bit halves of a 64-bit value. Shuffle-down computes a source lane respecting the subgroup width and uses GPU shuffle intrinsics. C ABI shuffle functions call the utility wrappers with `lanes::All`.

## Dependencies
It depends on `gpuintrin.h`, mapping helpers for lane IDs, and GPU builtins such as `__gpu_shuffle_idx_u32`, `__gpu_shuffle_idx_u64`, `__gpu_ballot`, and `__gpu_is_ptr_local`.

## Integration Points
Reduction and dynamic worksharing use lane masks, shuffles, and ballots. Shared-memory stack deallocation uses pointer classification.

## Risks
Shuffle width/source-lane semantics must match compiler-generated reduction code. Any mismatch across GPU targets can corrupt reductions.

## Test/Build Signals
Reduction and worksharing tests exercise these helpers indirectly. Build failures indicate missing target GPU intrinsics.
