# Research: sources/valgrind/coregrind/m_addrinfo.c

## Purpose

This file classifies an arbitrary address for Valgrind diagnostics and prints human-readable or XML-aware explanations. It is used by tools such as Memcheck to explain whether an address is part of a variable, data symbol, stack frame, heap block, arena block, object section, brk segment, mapped client segment, guard page, or unknown memory.

## Important APIs/Data Structures

- `VG_(describe_addr)(DiEpoch ep, Addr a, AddrInfo* ai)` fills an `AddrInfo` union/tag describing address `a`.
- `VG_(clear_addrinfo)(AddrInfo* ai)` releases ownership of strings/xarrays embedded in selected `AddrInfo` variants and resets the tag.
- `VG_(initThreadInfo)(ThreadInfo* tinfo)` initializes thread identity fields.
- `VG_(pp_addrinfo)(Addr a, const AddrInfo* ai)` prints a generic address explanation.
- `VG_(pp_addrinfo_mc)(Addr a, const AddrInfo* ai, Bool maybe_gcc)` prints Memcheck-flavored text, including the old GCC stack-pointer workaround wording.
- Static helpers include `find_tid_with_stack_containing`, `is_arena_BlockKind`, `opt_tnr_prefix`, `tnr_else_tid`, `pp_SegKind`, and `pp_addrinfo_WRK`.

Important data structures are `AddrInfo` and its tagged variants (`Addr_Variable`, `Addr_DataSym`, `Addr_Stack`, `Addr_Block`, `Addr_SectKind`, `Addr_BrkSegment`, `Addr_SegmentKind`, `Addr_Unknown`), `ThreadInfo`, `AddrArenaInfo`, `NSegment`, `BlockKind`, `SegKind`, and `StackPos`.

## Control Flow

`VG_(describe_addr)` implements a priority-ordered classification pipeline. It first asks debug info for high-level variable/location descriptions through `VG_(get_data_description)`. If that yields text, it returns `Addr_Variable`. It then tries low-level data symbols with `VG_(get_datasym_and_offset)`.

If symbolic data fails, it scans registered thread stacks. For an address within the active stack plus redzone, it builds a stack trace with `VG_(get_StackTrace)` and tries to identify the frame whose stack-pointer interval contains the address. The resulting `Addr_Stack` can include frame number, instruction pointer, stack position, thread id, and epoch.

Next, it asks the malloc/free arena layer through `VG_(describe_arena_addr)` and reports arena blocks as `Addr_Block`. If that fails, it tries debug-info section classification via `VG_(DebugInfo_sect_kind)`. It then performs stack-related last-ditch checks for below-SP accesses and guard pages by combining `VG_(stack_limits)`, thread-stack iteration, `VG_(am_find_nsegment)`, and Linux `VG_(is_guarded)`.

Finally it queries the address-space manager for client segments. A matching anonymous segment containing `VG_(brk_limit)` becomes `Addr_BrkSegment`; otherwise client anonymous/file/shared segments become `Addr_SegmentKind`, preserving permission bits and filenames for file mappings. If no classifier matches, the tag is `Addr_Unknown`.

`pp_addrinfo_WRK` switches on the tag and emits formatted explanations. Some variants trigger additional output, such as allocation/free stack traces for heap blocks, source/function lookup for stack frames, or a one-address stack trace for text-section addresses.

## Dependencies

The file depends on debug-info APIs (`pub_core_debuginfo.h`), executable contexts, stack traces, thread-state/stack iteration, malloc arena descriptions, address-space manager segment lookup, client `brk` state, output formatting, options (`VG_(clo_xml)`, `VG_(clo_backtrace_size)`), and xarray allocation for variable descriptions.

## Integration Points

Diagnostics from memory-error tools call this module to turn raw addresses into actionable explanations. The module bridges several subsystems: debug info supplies names and source locations, thread tracking supplies stack ranges, malloc/free supplies heap metadata, and aspacemgr supplies mapping ownership and permissions.

`AddrInfo` ownership is shared by callers and this file: callers receive allocated strings/xarrays from `VG_(describe_addr)` and must eventually call `VG_(clear_addrinfo)`.

## Risks

- Classification order matters. A variable description suppresses later stack/heap/segment classifications, so inaccurate debug info can dominate the explanation.
- Stack frame attribution uses heuristics over sampled stack pointers and a 64 MB frame-size sanity limit; unusual stacks may be classified only as generic stack memory.
- Guard page detection is platform-specific and explicitly notes FreeBSD limitations for newer stack growth behavior.
- `VG_(clear_addrinfo)` only frees fields for variants that allocate memory in this module; callers must respect the tag lifecycle to avoid leaks or double frees.
- Segment fallback depends on aspacemgr being synchronized with the kernel; stale segment state can produce misleading diagnostics.

## Test/Build Signals

Useful tests are diagnostic-output tests for global variables, data symbols, active stack addresses, below-stack-pointer addresses, heap blocks, freed blocks, Valgrind/client arenas, brk data, text/data sections, anonymous client mappings, file mappings, and unknown addresses. XML mode and Memcheck mode need separate formatting checks. Build signals include platform-conditional code paths for Linux guard pages, Solaris brk/file segment handling, and FreeBSD stack-guard behavior.
