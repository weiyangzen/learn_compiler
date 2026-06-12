# Research: sources/llvm-project/offload/plugins-nextgen/common/include/RecordReplay.h

## Purpose
This header declares target-independent kernel record/replay support. The subsystem reserves a device virtual-address region, redirects allocations into that region, records kernel input/output snapshots and metadata, and supports replaying kernels with stable virtual addresses.

## Important APIs/data structures
- `RecordReplayTy::StatusTy` distinguishes deactivated, recording, and replaying modes.
- `FormatTy` currently exposes only `Native`.
- `FileTy` names emitted artifact categories: prologue snapshot, epilogue snapshot, descriptor, globals, and program image.
- `HandleTy` carries the registered instance pointer and whether this call is active for record/replay work.
- `GlobalEntryTy` records global symbol name, size, and device address for global snapshots.
- `InstanceTy` identifies a kernel launch by kernel reference, team/thread/shared-memory launch configuration, stable hashes, optional replay outcome, timing, and occurrence count.
- `recordPrologue` and `recordEpilogue` bracket a kernel launch.
- `allocate` and `deallocate` implement the record/replay allocation path used by `GenericDeviceTy::dataAlloc`.
- `NativeRecordReplayTy` implements the native artifact format and filename scheme.

## Control flow
`GenericDeviceTy::initRecordReplay` constructs a `NativeRecordReplayTy` and calls `init`, which reserves the device virtual memory and creates the output directory. During kernel launch, `recordPrologue` registers the instance, emits descriptor/prologue artifacts only for the first occurrence during recording, and starts timing. `recordEpilogue` stops timing, optionally writes output snapshots, populates replay outcome data, and unregisters replay instances so they can run again.

Allocations during record or replay are satisfied from the reserved region with 16-byte alignment and monotonically increasing `CurrentSize`; frees are no-ops. Globals discovered through plugin global lookup are added with `addGlobal` and serialized by the native implementation.

## Dependencies
The header depends on shared offload API types, environment utilities, `OffloadError.h`, LLVM hashing/stable hashing, `MemoryBufferRef`, `raw_ostream`, and standard filesystem/mutex/chrono utilities. It is tightly coupled to `GenericKernelTy` and `GenericDeviceTy`, which are forward-declared here and used by the implementation.

## Integration points
`GenericDeviceTy::dataAlloc` and `dataDelete` route allocation/free operations to record/replay when active. `GenericKernelTy::launch` synchronizes before and after kernel execution and calls prologue/epilogue hooks. `GenericPluginTy::get_global` registers globals during recording. Replay outcome data flows through `KernelExtraArgsTy::ReplayOutcome`.

## Risks
Replay requires reserving the same virtual address as recorded; failure to get the exact address is fatal. The allocation model is monotonic and does not reclaim memory, so undersized record/replay memory fails with out-of-resources. Instance identity currently hashes kernel name and launch configuration, so collisions or same-name kernels across images would be risky. Snapshot size is derived from current allocated size while other allocations may occur; locking limits races but cannot make unrelated concurrent kernel behavior deterministic by itself.

## Test/build signals
Relevant tests should initialize record and replay modes, verify null virtual address rejection during replay, record descriptor/snapshot/globals/program files, replay with output snapshot reporting, exercise multiple occurrences of the same kernel, and check out-of-memory behavior in the reserved region. Build coverage comes from plugins implementing virtual-address allocation APIs and compiling the native record/replay implementation.
