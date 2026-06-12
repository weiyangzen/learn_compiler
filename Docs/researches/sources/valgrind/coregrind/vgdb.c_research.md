# Research: sources/valgrind/coregrind/vgdb.c

## Purpose
This file implements the `vgdb` utility, which bridges GDB and Valgrind's embedded gdbserver. It supports relay mode, standalone monitor-command mode, and extended-remote multi mode that launches Valgrind on `vRun`.

## Important APIs/Data Structures
- Global state includes `debuglevel`, `timestamp`, `vgdb_prefix`, optional `valgrind_path`, `vargs`, `shutting_down`, `shared32`, and `shared64`.
- `vmalloc`/`vrealloc` are fatal allocation wrappers shared with invoker code.
- Shared-memory macros access `written_by_vgdb`, `seen_by_valgrind`, and `vgdb_pid` for 32-bit or 64-bit Valgrind targets.
- FIFO/shared-memory helpers: `vgdb_prefix_default`, `map_vgdbshared`, `prepare_fifos_and_shared_mem`, `open_fifo`, `acquire_lock`, `read_buf`, `write_buf`, and `cleanup_fifos_and_shared_mem`.
- Invoker coordination uses `invoke_gdbserver_in_valgrind`, `max_invoke_ms`, and `cmd_time_out`.
- GDB remote-protocol helpers include `getpkt`, `send_packet`, `receive_packet`, `decode_hexstring`, `create_packet`, and checksum helpers.
- Main modes are implemented by `gdb_relay`, `standalone_send_commands`, and `do_multi_mode`.
- Process discovery and startup use `search_arg_pid`, `report_pid`, `fork_and_exec_valgrind`, `wait_for_gdb_connect`, `parse_options`, and `main`.

## Control Flow
`main` parses options, installs signal handlers when needed, finds or launches a Valgrind target, prepares communication endpoints, and dispatches to one of three modes. Relay mode opens the command/reply FIFOs, locks shared memory to avoid multiple vgdb clients, optionally starts an invoker thread, then polls GDB and Valgrind fds to shuttle packets. Standalone mode wakes the target with control-C, enters no-ack mode, sends `qRcmd` monitor packets, and prints `O` replies. Multi mode speaks enough extended remote protocol to answer GDB before a target exists, launches Valgrind on `vRun`, then hands off to relay mode.

## Dependencies
The file includes `vgdb.h`, `config.h`, POSIX networking/process/signal/thread headers, and `m_gdbserver/remote-utils-shared.h`. It depends on platform invoker implementations through the `vgdb.h` interface and on shared FIFO/mmap layout created by Valgrind's embedded gdbserver.

## Integration Points
It integrates with GDB's remote serial protocol, Valgrind gdbserver FIFOs, shared-memory counters, platform invokers, Valgrind process discovery through vgdb FIFO names, TCP listening for `--port`, and Valgrind launching in `--multi` mode. The `qSupported` handling is kept in sync with the embedded server's advertised capabilities.

## Risks
The code multiplexes signals, pthread cancellation, FIFOs, shared memory, and remote-protocol state, so cleanup order matters. Incorrect shared-memory size detection breaks 32-bit/64-bit cross-use. Two vgdb clients talking to one target are prevented by a byte lock; lock failures must remain clear. Multi-mode environment packets are acknowledged but largely TODO, so users may expect more environment handling than exists. Command timeout and invoker timing settings can terminate sessions if Valgrind is slow.

## Test/Build Signals
Build signals include POSIX socket/thread/mmap availability and platform invoker linkage. Runtime signals include `vgdb -l`, `-D`, monitor-command delivery, GDB relay sessions, TCP `--port`, extended-remote `--multi` launch, no-ack negotiation, signal handling for Ctrl-C/SIGTERM/SIGPIPE/SIGALRM, and gdbserver tests involving blocked targets.
