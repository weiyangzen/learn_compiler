# Research: sources/valgrind/include/pub_tool_addrinfo.h

## Purpose
This public tool header defines the data model and APIs for describing an arbitrary client address in diagnostics. Tools use it to explain whether an address belongs to heap, stack, data symbols, debug-info variables, sections, brk, or mapped client segments.

## Important APIs/Data Structures
Important enums are `BlockKind`, `AddrTag`, and `StackPos`. `ThreadInfo` carries both core thread id and optional tool-specific thread number. `AddrInfo` is a tagged union with variants for stack, block, data symbol, variable, section kind, brk segment, segment kind, unknown, and undescribed addresses. APIs are `VG_(initThreadInfo)`, `VG_(describe_addr)`, `VG_(clear_addrinfo)`, `VG_(pp_addrinfo)`, and `VG_(pp_addrinfo_mc)`.

## Control Flow
Callers initialize an `AddrInfo` with tag `Addr_Undescribed`, call `VG_(describe_addr)` with a debug-info epoch and address, optionally fill tool-specific `ThreadInfo` fields, print with `VG_(pp_addrinfo)` or Memcheck-specific `VG_(pp_addrinfo_mc)`, then release owned memory with `VG_(clear_addrinfo)`.

## Dependencies
The header includes `pub_tool_basics.h` for primitive Valgrind types and `pub_tool_aspacemgr.h` for `SegKind`. Some fields reference `ExeContext`, `XArray`, `DiEpoch`, and `VgSectKind` types available through the broader public header graph.

## Integration Points
Helgrind can use `ThreadInfo.tnr` to print stable tool thread numbers instead of reusable core thread ids. Error managers and tool diagnostics use this API to enrich address-related reports.

## Risks
`ThreadId` values can be reused after thread termination, so stale `AddrInfo` must be printed promptly or annotated with tool-specific `tnr`. Some union variants own allocated strings or arrays, making `VG_(clear_addrinfo)` necessary.

## Test/Build Signals
Build success confirms public type dependencies resolve. Runtime signal is precise address descriptions in tool error messages, especially stack/thread and heap allocation/free context.
