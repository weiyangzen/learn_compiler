# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/pty.cc

## Purpose

This file implements Cygwin pseudo-terminal master/slave behavior. It bridges POSIX pty semantics, Cygwin tty state, Windows named pipes, native-console process support, Windows ConPTY/pseudoconsole support, signal/job-control behavior, terminal line discipline, security descriptors, and process fork/exec handoff.

## Important APIs and Data Structures

- `fhandler_pty_master`, `fhandler_pty_slave`, and `fhandler_pty_common` are the main classes implemented here.
- `fhandler_pty_master::setup`, `open`, `close`, `read`, `write`, `ioctl`, `tcflush`, `ptsname_r`, `pty_master_thread`, and `pty_master_fwd_thread` manage pty allocation, pipes, control thread, forwarding thread, master I/O, packet mode, and window size changes.
- `fhandler_pty_slave::open`, `read`, `write`, `ioctl`, `tcgetattr`, `tcsetattr`, `setup_pseudoconsole`, `setup_for_non_cygwin_app`, `cleanup_for_non_cygwin_app`, `transfer_input`, and `setpgid_aux` implement slave-side terminal operations and native-process switching.
- `pipe_request`, `pipe_reply`, and `pipe_request_cmd` define the master control pipe protocol for duplicating pty handles, flushing input, and shutting down the control thread.
- Shared handles include cygwin and native input/output pipes, echo pipes, `input_available_event`, `input_transferred_to_cyg`, `input_mutex`, `output_mutex`, `pipe_sw_mutex`, and `attach_mutex`.
- `tty` shared state records termios, window size, process group, ConPTY activation, native-pipe ownership, code pages, and input-transfer state.

## Control Flow

Master setup allocates a tty slot, creates separate pipe pairs for Cygwin and native Windows traffic, creates echo and synchronization objects with security descriptors, starts a master control pipe thread, starts a native-output forwarding thread, records handles in shared `tty` state, initializes window size, and marks the caller as master. Slave open attaches to the shared tty slot, opens synchronization objects, creates an in-use handle with terminal permissions, then obtains the master-owned pipe handles either directly by `DuplicateHandle` or indirectly through the master control pipe.

Master writes represent user input. They may feed pseudoconsole startup responses, route input to native pipes when a native foreground process owns the terminal, convert character sets, process signals, transfer pending input between cygwin and native pipes, or run Cygwin `line_edit`. Slave reads wait on `input_available_event`, acquire `input_mutex`, read from the cygwin input pipe, honor canonical/noncanonical `VMIN`/`VTIME`-like behavior, react to EOF/error markers in shared tty state, and mask native-pipe switching while a Cygwin slave is actively reading.

Slave writes represent terminal output and run `process_opost_output` under `output_mutex`. Master reads drain echo output first, then slave output, handle packet mode, blocking/nonblocking waits, EOF when the slave side is gone, and optional output discard. The forwarding thread reads native process output, applies ConPTY escape-sequence workarounds and code-page conversion, then writes to the master side with or without output post-processing.

## Dependencies

This file depends on Cygwin fhandler, tty, process, signal, cygheap, security, dtable, registry, thread, ntdll, path, wait, and console infrastructure. Windows dependencies include named pipes, events, mutexes, `DuplicateHandle`, process/thread attributes, ConPTY APIs (`CreatePseudoConsole`, `ResizePseudoConsole`, `ClosePseudoConsole`), console attachment and mode APIs, native `NtOpenFile`/`NtQueryObject`, and security impersonation/access-check APIs. It also uses `/usr/bin/OpenConsole.exe` and `/bin/cygwin-console-helper.exe` in ConPTY setup paths.

## Integration Points

The pty handler is central to `/dev/ptmx`, `/dev/pty*`, `/dev/tty*`, controlling-terminal setup, process-group job control, `fork`/`exec` inheritance, `select`/read/write behavior, terminal ioctls, ACL/chmod/chown on pty objects, native Windows console applications launched from Cygwin, GDB/debuggee process creation hooks, and Windows pseudoconsole interoperation. It also integrates with Cygwin `/proc` descriptor names and tty allocation in shared memory.

## Risks

This is high-risk concurrency code. Correctness depends on strict lock ordering among input, output, pipe-switch, and console-attach mutexes. Native-pipe ownership can be handed across processes, so stale PIDs or failed `DuplicateHandle` calls can strand input/output. ConPTY setup has multiple fallback and cleanup paths involving helper processes, inherited handles, console attach/detach, and code-page restoration. Escape-sequence filtering is version- and terminal-sensitive. The source also contains complex process-creation hooks for native children, which can affect GDB/debugger behavior and deadlock avoidance. Many paths intentionally continue after best-effort failures, so regressions may appear only under specific console, service, or non-Cygwin child-process scenarios.

## Test and Build Signals

Build coverage should compile against current Windows ConPTY declarations, Cygwin tty/fhandler class declarations, native NT declarations, and helper-process path constants. Runtime tests should cover pty allocation via `/dev/ptmx`, slave open through direct and control-pipe handle duplication, canonical and raw input, echo, packet mode, `TIOCGWINSZ`/`TIOCSWINSZ` with `SIGWINCH`, background read/write job-control signals, close-induced EOF/SIGHUP, fork/exec inheritance, chmod/chown/ACL behavior, native console child execution with and without ConPTY, code-page conversion, ConPTY resize, Ctrl-C handling, GDB/debug-process hooks, and cleanup after abnormal native child termination.
