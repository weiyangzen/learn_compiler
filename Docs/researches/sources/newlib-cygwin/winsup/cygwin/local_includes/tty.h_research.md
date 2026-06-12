# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/tty.h

Purpose: Declares Cygwin's shared tty and pty state. It models terminal process groups, sessions, termios/winsize state, pty pipe handles, pseudoconsole state, ioctl exchange buffers, and the global tty table.

Important APIs/data structures: Constants define tty counts, buffer sizes, named event/mutex strings, control-flow markers, and console limits. `tty_min` stores session id, process group, stop flags, device id, last Ctrl-C time, console flag, last signal, termios, winsize, ioctl command/argument/return, and initialized status. `tty` extends it with master pid, transfer direction and console mode enums, master/slave/native pipe handles, pseudoconsole handles/state, code pages, forwarding state, service flags, and public methods for initialization, in-use handles, mutexes, pipe access, process group and pcon management. `tty_list` owns the fixed tty array. `lock_ttys` is an RAII lock for tty-table access.

Control flow: Tty code initializes entries, opens/creates in-use objects and mutexes, tracks slave liveness, switches input between Cygwin/native paths, handles pcon lifecycle, and propagates signals to process groups. Tty-table operations allocate and lock shared tty slots.

Dependencies: Includes `<sys/termios.h>` and `devices.h`; uses Windows `HANDLE`, `HWND`-like `HPCON`, pids, device macros, `IMPLEMENT_STATUS_FLAG`, and security attributes.

Integration points: Console, pty master/slave fhandlers, process groups, signal generation, `tc*` termios APIs, `ioctl`, `/dev/tty`, shared_info's `tty_list`, and pseudoconsole support depend on this header.

Risks: Shared tty state is cross-process and must be locked. Process-group/session mistakes can misdeliver terminal signals. Native/Cygwin pipe switching and pcon state are complex and platform-sensitive. Volatile stop flags are noted as a future mutex candidate.

Test/build signals: Runtime signals include pty open/close, controlling tty assignment, foreground/background signal behavior, termios and winsize ioctls, Ctrl-C timing, native child pty interaction, pseudoconsole activation, and tty slot reuse.
