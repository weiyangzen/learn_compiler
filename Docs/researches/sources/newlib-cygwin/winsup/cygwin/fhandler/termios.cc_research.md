# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/termios.cc

## Purpose

`termios.cc` provides common terminal/tty behavior shared by Cygwin console and pty handlers. It initializes termios defaults, manages foreground process groups and controlling terminals, implements background I/O checks, handles line editing and signal-generation characters, coordinates flow control, and prepares terminal handles for spawning Cygwin and non-Cygwin programs.

## Important APIs/Data Structures

- `fhandler_termios::tcinit()` initializes `termios` flags, control characters, speeds, and foreground process group.
- `tty_min::kill_pgrp()` and `tty_min::is_orphaned_process_group()` inspect Cygwin process tables and deliver signals to terminal process groups.
- `fhandler_termios::bg_check()` enforces POSIX foreground/background terminal rules for reads, writes, and terminal-setting changes.
- `process_sigs()`, `process_stop_start()`, `line_edit()`, `eat_readahead()`, and `echo_erase()` implement canonical/noncanonical input processing, echoing, signal keys, UTF-8-aware erasure, and software flow control.
- `spawn_worker` prepares console/pty state for child processes, especially non-Cygwin console applications.

## Control Flow

Initialization sets Linux-like default input/output/control/local flags and control characters. `tcsetpgrp()` verifies the caller's session, performs background checks using `SIGTTOU`, updates the tty foreground process group, and notifies console process groups when needed. `tcgetpgrp()` and `tcgetsid()` verify that the file is the current controlling terminal before returning tty state.

For terminal I/O, `bg_check()` allows foreground access, non-controlling-terminal access, or writes without `TOSTOP`; otherwise it checks ignored/blocked SIGTT* handling, orphaned process groups, and optionally sends SIGTTIN/SIGTTOU. Input processing in `line_edit()` consumes bytes, strips or maps CR/LF according to input flags, calls `process_sigs()` for VINTR/VQUIT/VSUSP and debugger/native-process cases, applies IXON/IXANY/VDISCARD flow control, handles canonical editing characters, writes readahead through `accept_input()`, and reports whether input completed, signaled, errored, or hit a full pipe.

Spawning support scans standard descriptors for pty slaves or consoles, configures native console/pty state for non-Cygwin apps, detects console-subsystem executables, duplicates handle sets for cleanup, and later restores pty/console state. Additional helpers detect live native processes and enumerate console process IDs for pseudo-console handoff and native process coordination.

## Dependencies

The file depends on Cygwin process metadata (`pinfo`, `winpids`, process groups, sessions), tty shared state, signal delivery, TLS signal masks, fd table enumeration, console and pty handler methods, NT path helpers, Windows console APIs, PE header inspection, and Cygwin cancellation/signal wait helpers.

## Integration Points

This code is called by console and pty handlers for termios initialization, read-side line discipline, job-control checks, `TIOCSCTTY`, `tcflow`, `tcsetpgrp`, `tcgetpgrp`, `tcgetsid`, signal flushing, fstat device reporting, and child-process spawn setup/cleanup. It bridges Cygwin terminal semantics with native Windows console control events for non-Cygwin applications and debugger scenarios.

## Risks

Job control is sensitive to process-table races, ignored or blocked signals, orphaned group detection, and mixed Cygwin/non-Cygwin foreground groups. Signal-key handling has many special cases for native shells, native inferiors under GDB, pseudo consoles, and console attach/detach behavior. Canonical editing depends on readahead buffer invariants and UTF-8 continuation-byte handling. `mutex_timeout` changes for debug-spawn cases to avoid deadlocks. PE subsystem detection intentionally defaults to console behavior on uncertainty, which is safer for handles but may over-configure GUI apps.

## Test/Build Signals

Build signals include references to console, pty, tty, signal, TLS, child-info, and NT headers. Runtime coverage should include canonical erase/word erase/kill/reprint/EOF/EOL behavior, noncanonical chunking, CR/LF input flag combinations, IXON/IXANY/VDISCARD flow control, foreground and background read/write/tcsetpgrp cases, orphaned process groups returning `EIO`, VINTR/VQUIT/VSUSP delivery, NOFLSH flushing, mixed Cygwin/native process groups, GDB inferior handling, `TIOCSCTTY`, `tcflow`, pty/console spawn setup for Cygwin and non-Cygwin programs, and pseudo-console cleanup.
