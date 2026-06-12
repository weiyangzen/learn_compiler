# Research: sources/valgrind/coregrind/m_gdbserver/m_gdbserver.c

## Purpose

`m_gdbserver.c` integrates Valgrind's core execution engine with the embedded GDB remote server. It decides when translations need gdbserver instrumentation, manages breakpoints and watchpoints, invokes the packet server, handles vgdb ptrace-forced entry, reports signals/syscalls/exits, and emits IR helper calls for single-stepping and breakpoints.

## Important APIs/Data Structures

- `CallReason` records why gdbserver is entered: initialization, vgdb, core error, break, watch, signal, or exit.
- `GS_Address` entries in `gs_addresses` track breakpoints and single-step jump targets.
- `GS_Watch` entries in `gs_watches` track data watchpoints by address, length, and `PointKind`.
- Public integration APIs include `VG_(gdbserver)`, `VG_(gdbserver_activity)`, `VG_(invoke_gdbserver)`, `VG_(gdbserver_report_signal)`, `VG_(gdbserver_report_fatal_signal)`, `VG_(gdbserver_report_syscall)`, `VG_(gdbserver_exit)`, and `VG_(instrument_for_gdbserver_if_needed)`.
- Runtime helpers `VG_(helperc_CallDebugger)` and `VG_(helperc_invalidate_if_not_gdbserved)` are inserted into translated code.
- `catching_syscalls`, `syscalls_to_catch`, `ignore_this_break_once`, and busy/interrupt counters maintain debugger state.

## Control Flow

`call_gdbserver` lazily initializes breakpoint/watchpoint tables, gdbserver buffers, and FIFOs, then runs `server_main` unless the call was only for initialization. After the packet loop returns, it updates single-step instrumentation, clears temporary jump instrumentation when leaving single-step mode, checks sanity, and longjmps to the scheduler if GDB changed the current PC.

Breakpoint insertion records addresses in `gs_addresses` and discards affected translations so future blocks include debugger calls. Single stepping instruments blocks broadly and adds `GS_jump` entries for outgoing targets so execution continues through instrumented translations. Watchpoints are delegated to a tool callback; write watchpoints switch into single-step mode so the write completes before reporting.

`VG_(invoke_gdbserver)` is the ptrace entry used by external `vgdb` when Valgrind threads are blocked. It avoids non-reentrant core calls until it verifies all threads are in interruptible states, then calls gdbserver and returns control to vgdb via SIGSTOP or the Solaris agent-thread exit path. Signal, syscall, and exit reporting store event state in target-low code, enter gdbserver, and honor GDB pass/ignore decisions.

`VG_(instrument_for_gdbserver_if_needed)` clones an IRSB when breakpoints, jumps, full instrumentation, or single stepping require it. It injects IP writes and `helperc_CallDebugger` after `Ist_IMark` statements, plus exit-target invalidation for single-step coverage.

## Dependencies

- Valgrind core headers for thread state, scheduler, translation table invalidation, VEX IR, debug info, options, syscalls, signals, hash tables, and xarrays.
- `server.h` and the gdbserver target-low interface for packet handling and target state.
- `remote-utils.c` transport functions.
- Tool-provided watchpoint callback through `VG_(needs_watchpoint)`.

## Integration Points

The scheduler calls `VG_(gdbserver_activity)` and `VG_(gdbserver)` at startup, errors, interrupts, and shutdown. The translator calls `VG_(instrument_for_gdbserver_if_needed)` to add debugger helpers to guest IR. Error, signal, syscall, fork, and exit paths call the reporting APIs. `server.c` is the packet command processor entered from this file.

## Risks

This file sits on fragile execution boundaries: ptrace entry must avoid reentrant core calls, fork cleanup must not reuse parent FIFOs, and PC changes require scheduler longjmp handling. Translation invalidation must be conservative enough for breakpoints/single-step but not invalidate unrelated blocks unnecessarily. Watchpoint reporting depends on tool support and correct overlap checks. Global state and `busy` counters assume serialized gdbserver entry.

## Test/Build Signals

Runtime signals include attaching with `vgdb`, setting/removing breakpoints, stepping across direct and indirect jumps, changing PC from GDB, data watchpoint stops, syscall catchpoints, signal pass/ignore behavior, fork child cleanup, and detach/reconnect. Build signals include successful VEX IR helper generation on supported architectures and clean builds with/without tool watchpoint support.
