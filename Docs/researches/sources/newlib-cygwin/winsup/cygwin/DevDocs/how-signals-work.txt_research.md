# Research: sources/newlib-cygwin/winsup/cygwin/DevDocs/how-signals-work.txt

## Purpose
This developer note describes Cygwin's Unix-like signal implementation over Windows threads, pipes, generated assembly wrappers, `_cygtls`, and thread context manipulation.

## Important APIs/Data Structures
Important pieces include the signal thread, `_pinfo.sendsig`, `sigpacket`, `sig_send`, `_sigfe`, `_sigbe`, `sigdelayed`, `sigreturn`, `cygwin.din`, `gendef`, generated `sigfe.s`, `setup_handler`, `_cygtls`, `signal_arrived`, `call_signal_handler_now`, `SuspendThread`, `GetThreadContext`, `SetThreadContext`, and `ResumeThread`.

## Control Flow
At process startup, a secondary signal thread waits on a pipe for `sigpacket` data. Exported Cygwin functions marked `SIGFE` are wrapped so code entering/leaving Cygwin maintains a signal shadow stack. When a signal arrives, `sigpacket::process` chooses ignore/terminate/stop/sigwait/handler behavior. `setup_handler` either arranges for `sigdelayed` to run when a Cygwin function returns, calls a handler immediately for restartable blocking calls, or suspends user-code threads and redirects their context to the signal trampoline.

## Dependencies
The implementation depends on generated assembly from `cygwin.din`, `_cygtls` per-thread state, Windows thread suspension/context APIs, Cygwin process metadata, and POSIX signal/action/mask semantics.

## Integration Points
Signals interact with syscalls, blocking I/O, wait functions, tty-generated signals, pthread-directed signals, process termination/stop behavior, and errno restoration.

## Risks
The document is marked incomplete/out-of-date, so details must be cross-checked before modifying code. Suspending threads in unsafe Win32 API locations can be dangerous. Correct signal delivery depends on precise stack/context manipulation and generated wrapper coverage.

## Test/Build Signals
Signals include generated `sigfe.s`, successful `kill`, tty Ctrl-C, `sigwait`, `SA_RESTART` behavior for read/wait, signal interruption of blocking syscalls, and fault signals such as SIGSEGV.
