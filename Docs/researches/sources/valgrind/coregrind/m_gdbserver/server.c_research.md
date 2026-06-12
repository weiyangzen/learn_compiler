# Research: sources/valgrind/coregrind/m_gdbserver/server.c

## Purpose

`server.c` is the command processor for Valgrind's embedded GDB remote server. It receives remote packets, dispatches GDB protocol requests, handles Valgrind monitor commands, serves XML/auxv/exec/siginfo qXfer data, performs register and memory operations, and resumes or terminates the guest.

## Important APIs/Data Structures

- Thread-selection globals: `cont_thread`, `general_thread`, `step_thread`, `thread_from_wait`, and `old_thread_from_wait`.
- `pass_signals[TARGET_SIGNAL_LAST]` stores GDB's signal pass-through policy.
- `resume_reply_packet_needed` records whether the next server entry must send a stop reply for the previous resume request.
- `own_buf` and `mem_buf` are packet/memory scratch buffers allocated in `gdbserver_init`.
- Core APIs include `gdbserver_init`, `gdbserver_terminate`, `server_main`, `handle_set`, `handle_query`, `handle_gdb_monitor_command`, `VG_(client_monitor_command)`, and `VG_(print_all_stats)`.
- Monitor output uses `initial_valgrind_sink`, `command_output_to_log`, `reset_valgrind_sink`, and `print_to_initial_valgrind_sink`.

## Control Flow

`gdbserver_init` initializes target-low state and packet buffers. `server_main` calls `valgrind_wait` to snapshot the current stop status, then loops over packets from `getpkt`. Before processing new requests, it sends a pending resume reply if needed. Terminal `W` or `X` status exits the loop quickly.

Packet dispatch covers `Q` settings, `q` queries, thread selection (`H`), full and single-register access (`g`, `G`, `P`), memory reads/writes (`m`, `M`, `x`, `X`), continue/step with optional signal (`c`, `s`, `C`, `S`), breakpoint/watchpoint insert/remove (`Z`, `z`), detach (`D`), kill (`k`), thread liveness (`T`), and unsupported extended requests. Resume packets call `myresume`, which records that a future stop reply is needed and returns control to Valgrind.

Monitor commands are decoded from `qRcmd`, routed first through Valgrind core commands such as `v.info`, `v.set`, `v.wait`, `v.kill`, `v.translate`, `v.do`, and `v.clo`, then optionally through the tool's client-request handler. Output is redirected to GDB monitor packets or restored to the original log sink depending on monitor settings.

`handle_query` serves thread lists, TLS address lookup, target XML feature files, auxv, exec-file path, pending siginfo, qSupported capabilities, qAttached semantics, executable/argument reporting, and thread extra info.

## Dependencies

- `server.h`, `regdef.h`, and gdbserver target-low APIs.
- Register cache helpers for register packets.
- Remote utility helpers for packet I/O, escaping, hex conversion, and packet decoding.
- Valgrind core options, translation, memory, address-space, debug-info, error, scheduler, syscall, and file-descriptor APIs.
- Tool callbacks via `VG_(needs).client_requests`, `VG_(needs).print_stats`, and optional location info.

## Integration Points

`m_gdbserver.c` enters `server_main` for all debugger stops and calls `gdbserver_init`/`gdbserver_terminate` for lifecycle. `remote-utils.c` supplies transport. Target-low code implements `valgrind_wait`, `valgrind_resume`, register access, memory access, target XML, thread selection, watchpoint operations, and signal/syscall event state. GDB clients interact with this file through the standard remote protocol and Valgrind-specific `monitor` commands.

## Risks

The packet loop trusts many packet shapes after minimal validation; malformed packets can hit assumptions such as comma/equal delimiters. Buffer sizing is guarded in qXfer paths but depends on consistent `PBUFSIZ` clamping. Register writes are allowed only for runnable/yielding threads because changing PC/SP in other states is unsafe. Monitor command output redirection must restore sinks after tool callbacks. qSupported must stay in sync with `vgdb.c` and the actual implemented packets.

## Test/Build Signals

Runtime signals include GDB attach, qSupported negotiation, no-ack mode, thread enumeration, register read/write, memory read/write including binary `X`, target XML retrieval, auxv/exec/siginfo qXfer reads, monitor command behavior, break/watch insert/remove, detach/reopen, kill, continue, and step. Build signals include successful compilation across targets with different XML/register sets and optional tool monitor support.
