# Research: sources/valgrind/include/pub_tool_gdbserver.h

## Purpose

`pub_tool_gdbserver.h` exposes support for Valgrind's remote GDB protocol integration. Tools can let GDB attach, participate in breakpoint/watchpoint handling, print to GDB, parse monitor commands, and request runtime statistics.

## Important APIs and Data Structures

`VG_(gdbserver)` starts or stops the server depending on whether `tid` is nonzero or zero. `PointKind` distinguishes `software_breakpoint`, `hardware_breakpoint`, `write_watchpoint`, `read_watchpoint`, and `access_watchpoint`; `VG_(ppPointKind)` formats it. `VG_(is_watched)` checks and may invoke gdbserver on matching accesses. `VG_(needs_watchpoint)` registers a tool callback for inserting and removing watched address ranges. `VG_(gdb_printf)` sends monitor output. `kwd_report_error` controls `VG_(keyword_id)` diagnostics. `VG_(strtok_get_address_and_size)` parses monitor addresses and sizes, and `VG_(print_all_stats)` reports core/tool/memory statistics.

## Control Flow

On an error or explicit request, a tool calls `VG_(gdbserver)(tid)` to wait for or service a GDB connection. For watchpoints, the core asks the tool to insert or remove watched intervals, and the tool calls `VG_(is_watched)` when its instrumentation observes an access. Monitor command parsing uses `keyword_id`, tokenization, address parsing, and `gdb_printf`.

## Dependencies

It includes `pub_tool_basics.h`. It depends conceptually on the core gdbserver, the tool's memory-access model, `strtok_r` parsing behavior from libcbase, and Valgrind output routing.

## Integration Points

The header integrates with error reporting, vgdb monitor commands, tool watchpoint support, software breakpoint instrumentation in translation, and runtime diagnostics. Memcheck-style addressability tracking is an example consumer for watchpoints.

## Risks

Watchpoint support is only reliable if the tool can map memory accesses to watched intervals and distinguish access kinds. Overlapping watch intervals have undefined behavior. `gdb_printf` bypasses normal output-control settings, so it should be reserved for GDB/vgdb-facing monitor output.

## Test and Build Signals

Signals include vgdb attach tests, software breakpoint tests, monitor command parsing tests, watchpoint hits for read/write/access kinds, lost-GDB-connection output fallback, and dynamic stats printing. Build signals include varargs format checking on `VG_(gdb_printf)`.
