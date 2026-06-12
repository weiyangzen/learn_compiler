# Research: sources/llvm-project/offload/include/Shared/Debug.h

## Purpose
This header provides debug, info, error, and reporting utilities shared by libomptarget, liboffload, and plugins.

## Important APIs and Data Structures
It defines `OpenMPInfoType`, `getInfoLevel`, pointer formatting macros, message/error macros, `odbg_ostream`, debug settings/filter structures under `OMPTARGET_DEBUG`, `ODBG`/`ODBG_OS`/`ODBG_IF`, offload debug type constants, OpenMP target debug levels, `REPORT()`, and compatibility helpers for legacy `INFO` messages.

## Control Flow
`getInfoLevelInternal()` lazily reads `LIBOMPTARGET_INFO`. When `OMPTARGET_DEBUG` is compiled in, debug settings are lazily parsed from `LIBOMPTARGET_DEBUG` or `LIBOFFLOAD_DEBUG`, filters are applied by component/type/level, and `odbg_ostream` prefixes buffered output. Without debug support, debug macros compile to no-op streams or statements.

## Dependencies
It depends on LLVM raw streams, formatting utilities, string helpers, atomics, mutexes, variadic formatting, and runtime macros such as `TARGET_NAME` and `DEBUG_PREFIX` supplied by users.

## Integration Points
The whole offload runtime uses `INFO`, `ODBG`, and `REPORT` for diagnostics. `EnvironmentVar.h`, `Profile.h`, `OffloadPolicy.h`, OMPT connector code, mapping code, and plugins rely on these utilities.

## Risks
Debug behavior differs substantially between `OMPTARGET_DEBUG` and non-debug builds. Environment parsing uses `std::stoi` for `LIBOMPTARGET_INFO`, so invalid input can throw during lazy initialization. Macros require correct `TARGET_NAME`/`DEBUG_PREFIX` definitions.

## Test and Build Signals
Debug builds should verify filtered output for `LIBOMPTARGET_DEBUG` and info output for `LIBOMPTARGET_INFO`. Normal builds should ensure diagnostics still use `REPORT()` and fatal/error paths correctly.
