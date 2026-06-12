# Research: sources/rust/library/std/src/sys/pal/windows/c.rs

## Purpose
This file defines Windows C/Win32/NT ABI items used by the standard library that are not supplied directly by libc, and wires imports or compatibility fallbacks for selected Windows APIs.

## Important APIs and Data Structures
It re-exports generated `windows_sys` bindings, defines `WCHAR`, `INVALID_HANDLE_VALUE`, process exit constants, selected initializer constants, `nt_success`, constructors for `OBJECT_ATTRIBUTES` and `IO_STATUS_BLOCK`, reparse buffer structs, and imported functions such as `ProcessPrng`, `NtCreateNamedPipeFile`, synchronization wait/wake APIs, keyed event APIs, UWP NT file APIs, and `GetHostNameW`.

## Control Flow
Most content is declarative. `OBJECT_ATTRIBUTES::with_length` returns a zeroed-style structure with `Length` set. `IO_STATUS_BLOCK::status` reads the status union field. Compatibility macros define fallback implementations for functions unavailable on older Windows versions, such as thread description APIs and `GetTempPath2W`.

## Dependencies
The file depends on core FFI types, `CStr`, pointer helpers, local `windows_sys`, `windows_link` macros, and compatibility macros defined elsewhere in the Windows PAL.

## Integration Points
Higher-level Windows modules use these ABI definitions for files, pipes, random generation, synchronization, paths, networking, and compatibility with older Windows versions.

## Risks
ABI layout correctness is critical, especially for reparse buffers and NT structs. Some structs warn against taking references because trailing data/provenance can be wrong. Optional and fallback imports must match supported Windows version policy.

## Test and Build Signals
No direct tests in this file. Windows target builds and higher-level filesystem, networking, random, and synchronization tests validate the definitions.
