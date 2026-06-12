# Research: sources/rust/library/std/src/sys/pal/itron/abi.rs

## Purpose
Declares the μITRON/TOPPERS ABI types, constants, object creation structs, and external service calls used by the ITRON PAL.

## Important APIs/Data Structures
Defines scalar aliases such as `ID`, `RELTIM`, `TMO`, `SYSTIM`, `ER`, `MODE`, `ATR`, `FLGPTN`, and `PRI`. Constants cover task IDs, timeout sentinel values, object attributes, and error codes. `T_CSEM`, `T_CFLG`, `T_CMTX`, and `T_CTSK` are `repr(C)` creation parameter structs. The extern block links `__asp3_*` service calls.

## Control Flow
This file has no Rust runtime control flow. It provides raw imported functions that other modules call inside unsafe blocks.

## Dependencies
Depends on raw C integer types and target linker symbols supplied by the ASP3/TOPPERS environment.

## Integration Points
Used by ITRON error handling, task queries, parking, spin synchronization, timing, and kernel-object creation code. Link names must match the platform-provided system call veneers.

## Risks
ABI drift is critical: wrong type widths, constants, struct layouts, or link names can corrupt kernel calls. `TA_INHERIT` is cfg-gated for Solid ASP3. Error constants are negative and are interpreted by `error.rs`.

## Test/Build Signals
Target builds and link tests validate symbol names. Runtime signals include creating tasks/flags/mutexes, querying task IDs/priorities, sleeping/waking, and exercising all error mappings.
