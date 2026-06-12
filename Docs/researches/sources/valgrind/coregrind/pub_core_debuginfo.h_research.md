# Research: sources/valgrind/coregrind/pub_core_debuginfo.h

## Purpose
Declares core debug information services for symbol loading, address naming, stack unwinding metadata, debuginfo epochs, and symbol traversal.

## Important APIs/Data Structures
Key APIs include `VG_(di_initialise)`, mmap/munmap/mprotect notifications, explicit load/discard functions, raw/no-CXX name lookup, `D3UnwindRegs`, `VG_(use_CF_info)`, `VG_(use_FPO_info)`, `SymAVMAs`, symbol iteration, TOC lookup, and slow symbol lookup.

## Control Flow
Mapping notifications load or discard `DebugInfo`. Stack unwinding queries CFI/FPO data by epoch. Symbol consumers traverse loaded debug info or resolve addresses to names.

## Dependencies
Includes `pub_tool_debuginfo.h`; platform and architecture guards shape available APIs and register structures.

## Integration Points
Used by stacktrace, xtree output, redirection, loader, gdbserver, scheduler diagnostics, and error reporting.

## Risks
Epoch staleness can invalidate cached unwind/name results. Platform-specific register structs must match unwind implementation. Symbol lookup is explicitly slow when scanning all objects.

## Test/Build Signals
Tests should cover object load/unload, line/function lookup, CFI and FPO unwind steps, ppc64 TOC metadata, debuginfo generation changes, and platform-specific mapping notifications.
