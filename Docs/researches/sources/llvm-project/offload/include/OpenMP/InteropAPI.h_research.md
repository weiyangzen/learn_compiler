# Research: sources/llvm-project/offload/include/OpenMP/InteropAPI.h

## Purpose
This header defines internal OpenMP interop object types and helper tables used to coordinate target and targetsync interop with plugins and per-thread state.

## Important APIs and Data Structures
Important types include `kmp_interop_type_t`, `interop_attrs_t`, `interop_spec_t`, `interop_flags_t`, `interop_ctx_t`, `dep_pack_t`, `omp_interop_cb_instance_t`, `omp_interop_val_t`, `InteropTableEntry`, and `InteropTblTy`. `omp_interop_val_t` stores device id, vendor/runtime ids, async info, device info, ownership, cleanliness, plugin property, and completion callbacks.

## Control Flow
Interop objects are constructed with fixed device and interop type, can be checked for compatibility, marked clean/dirty, flushed, synchronized, released, and reset. Completion callbacks are stored, run in order, and cleared. Implicit interop objects are tracked per thread through `PerThreadTable`.

## Dependencies
It depends on copied OpenMP API declarations in `omp.h`, `PerThreadTable.h`, `omptarget.h`, `llvm::Expected`, `DeviceTy`, and target async/device info ABI structures.

## Integration Points
OpenMP interop runtime entry points, plugins, and target dispatch code use this header to expose foreign runtime objects such as queues, contexts, devices, and events. `syncImplicitInterops` ties implicit objects back to thread/task execution.

## Risks
Ownership uses integer global thread ids and a `no_owner` sentinel, so incorrect owner transitions can leak or reuse implicit interop objects incorrectly. Plugin-specific `rtl_property` is opaque and requires backend discipline.

## Test and Build Signals
Interop tests should validate property queries, targetsync behavior, nowait dispatch, callback execution, and compatibility checks across device ids and foreign runtime ids.
