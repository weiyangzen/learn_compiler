# Research: sources/llvm-project/offload/include/OpenMP/Mapping.h

## Purpose
This header declares the host-to-device pointer mapping subsystem for OpenMP/OpenACC offload, including map table entries, reference counts, shadow pointer tracking, mapper state, and target data operations.

## Important APIs and Data Structures
Key types include `MappingConfig`, `ShadowPtrInfoTy`, `HostDataToTargetTy`, `HostDataToTargetMapKeyTy`, `TargetPointerResultTy`, `LookupResult`, `MapComponentInfoTy`, `MapperComponentsTy`, `AttachMapInfo`, `StateInfoTy`, and `MappingInfoTy`. Important functions include `targetDataBegin`, `targetDataEnd`, `targetDataUpdate`, `processAttachEntries`, and `dumpTargetPointerMappings`.

## Control Flow
Mapping begins by looking up or creating host-data entries, optionally transferring data and updating dynamic or hold reference counts. Target data end decrements counts, handles skipped/duplicate FROM transfers, processes releases, and may erase/deallocate entries. Attach entries are deferred until other maps complete. `TargetPointerResultTy` locks an entry while the result object is alive.

## Dependencies
The header depends on `ExclusiveAccess.h`, `Shared/EnvironmentVar.h`, `omptarget.h`, LLVM `SmallSet`, `SmallVector`, and DenseMap support. It also depends on `DeviceTy` and `AsyncInfoTy` implementations supplied elsewhere.

## Integration Points
`DeviceTy` owns a `MappingInfoTy` instance and exposes mapping operations through target data, kernel launch, pointer association, and transfer APIs. Compiler-emitted map flags from `omptarget.h` drive the behavior.

## Risks
This is highly concurrency-sensitive: callers must acquire the map mutex before entry mutexes. Reference count semantics include infinite counts and OpenACC hold counts, making deletion logic delicate. Shadow pointer replacement for Fortran descriptors depends on full descriptor content comparisons.

## Test and Build Signals
The strongest signals are target data begin/end/update tests, mapper tests, pointer attachment tests, unified shared memory tests, OpenACC hold/delete behavior, and threaded tests that stress concurrent target data end.
