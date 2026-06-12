# Research: sources/valgrind/drd/drd_error.h

## Purpose
`drd_error.h` declares DRD error kinds, per-error payload structures, address-description helpers, and the public error/tracing functions used by other DRD modules.

## Important APIs/Data Structures
`DrdErrorKind` enumerates all DRD tool error kinds and string names for suppression/XML output. `AddrInfo` describes a faulting address. Payload structures include `DataRaceErrInfo`, `MutexErrInfo`, `CondErrInfo`, `CondDestrErrInfo`, `CondRaceErrInfo`, `CondWaitErrInfo`, `SemaphoreErrInfo`, `BarrierErrInfo`, `RwlockErrInfo`, `HoldtimeErrInfo`, `GenericErrInfo`, `InvalidThreadIdInfo`, and `UnimpClReqInfo`.

## Control Flow
The header does not execute code. It defines the shape of data passed to `VG_(maybe_record_error)` and declares registration/tracing helpers implemented by `drd_error.c`.

## Dependencies
It includes bitmap access types, DRD thread IDs, Valgrind basics, debug info, and error-manager declarations. Other modules include it to construct correctly typed error payloads.

## Integration Points
Barrier, condition, hb, client request, load/store, and client-object paths use these structures when reporting errors. `drd_error.c` relies on the string macros and enum values for pretty printing and suppression recognition.

## Risks
The comment states that the first field of each error info structure must be the DRD thread ID; violating that breaks thread preambles in reports. Adding an error kind requires updating pretty printing, size calculation, suppression parsing, name mapping, and tests.

## Test/Build Signals
Compilation catches missing structure declarations in reporters. Runtime tests that generate every error kind validate payload size, formatting, XML kind names, and suppression matching.
