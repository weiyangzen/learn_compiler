# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/sigproc.h

Purpose: Declares Cygwin's signal-processing and child-process coordination interfaces. It defines internal signal commands, process subcommands, signal packets, dispatch helpers, and RAII locks for fork-sensitive regions.

Important APIs/data structures: Negative internal signals include `__SIGFLUSH`, `__SIGCOMMUNE`, `__SIGHOLD`, `__SIGNOHOLD`, `__SIGSETPGRP`, and thread-exit/pending controls. `procstuff` enumerates child/wait/exec process manager requests. `sigpacket` carries `siginfo_t`, target pid, TLS pointer, mask pointer, wakeup/thread handle, links, and processing/setup methods. `lock_signals`, `lock_pthread`, and `hold_everything` provide scoped locking around fork/exec and signal-sensitive operations. `no_thread_exit_protect` stores a static guard flag.

Control flow: Signal senders build `siginfo_t` and call `sig_send`; dispatch code processes pending packets, updates masks, handles suspend/wait, clears or sets pending bits, and terminates or exits threads as needed. `hold_everything` establishes lock order for fork: pthread, signals, then process.

Dependencies: Includes `<signal.h>` and `sync.h`; references `_pinfo`, `_cygtls`, `pthread`, `lock_process`, `sigaction`, Windows handles, and Cygwin signal masks.

Integration points: POSIX signal APIs, process killing, process groups, fork/exec, wait interruption, commune requests, pthread atfork handling, and delayed signal trampoline code all use this header.

Risks: Lock order is documented as critical; changing it can deadlock fork or signal exit paths. Internal negative signals must not collide with real signals. RAII destructors intentionally skip unlocks in child paths, so misuse can leave locks held.

Test/build signals: Runtime signals include `kill`, process-group delivery, pending mask changes, `sigsuspend`, `sigwait`, fork under signal load, exec cleanup, thread cancellation/exit, and lock-order stress tests.
