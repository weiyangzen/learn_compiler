# Research: sources/llvm-project/offload/plugins-nextgen/common/src/RecordReplay.cpp

## Purpose
This file implements native kernel record/replay behavior: virtual-address memory reservation, monotonic allocation from the reserved range, kernel instance tracking, descriptor generation, memory snapshots, global snapshots, program image recording, timing, and replay outcome reporting.

## Important APIs/data structures
- `RecordReplayTy::InstanceTy` computes stable hashes for kernel name and launch configuration.
- `init` reserves device memory at a suggested or provided virtual address and creates the output directory.
- `deinit` optionally emits an instance report and releases the reserved virtual address range.
- `registerInstance` and `unregisterInstance` maintain the instance set and occurrence counts.
- `allocate` returns 16-byte-aligned slices from the reserved region; `deallocate` is a no-op.
- `recordPrologue` and `recordEpilogue` implement the generic launch bracketing contract.
- `NativeRecordReplayTy` writes JSON descriptors, input/output snapshots, globals files, and image files.

## Control flow
Initialization requires a non-null requested virtual address in replay mode, otherwise it asks the device for a suggested address. It calls `allocateWithVirtualAddress`, verifies replay address identity, records the allocation bounds, and creates the output directory.

During recording, the first occurrence of a kernel/configuration instance writes a descriptor, prologue memory snapshot, globals snapshot, and image file, then starts timing. The epilogue stops timing and writes an output snapshot when configured. During replay, the prologue only registers/times the instance, and the epilogue may write replay output, populate `KernelReplayOutcomeTy`, and unregister the instance.

Native descriptors are JSON with kernel name, argument count, launch dimensions, shared memory, trip count, device id, virtual allocation address/size, user launch limits, argument pointers, and offsets. Snapshots copy current record/replay memory from device to host and write raw bytes.

## Dependencies
The implementation depends on `PluginInterface.h`, shared API types, `ErrorReporting.h`, shared pointer utilities, LLVM JSON support, memory buffers, raw output streams, and filesystem APIs. Device-specific VA allocation, data retrieval, and image memory are supplied through `GenericDeviceTy` and `GenericKernelTy`.

## Integration points
`GenericDeviceTy::initRecordReplay` constructs this implementation. `GenericKernelTy::launch` calls prologue and epilogue around `launchImpl`. `GenericDeviceTy::dataAlloc` routes allocations to `RecordReplayTy::allocate` while active. `GenericPluginTy::get_global` records globals for later serialization.

## Risks
The reserved memory model can run out because allocations are never reclaimed while active. File writes use raw byte snapshots and target virtual addresses, so replay validity depends on deterministic allocation order and identical virtual-address reservation. Descriptor `ArgOffsets` are currently emitted as zeros in the native path, which is correct only if replay consumers expect that representation. Instance deallocation during replay invalidates the referenced instance immediately, so code must not access it after `unregisterInstance`.

## Test/build signals
Tests should verify emitted file names and extensions, JSON descriptor fields, memory snapshot sizes, global serialization layout, image recording, report output, replay outcome file/time fields, repeated kernel occurrences, and failures for missing virtual addresses or insufficient reserved memory. Build signals include plugins with `allocateWithVirtualAddress` and `deallocateWithVirtualAddress` implementations.
