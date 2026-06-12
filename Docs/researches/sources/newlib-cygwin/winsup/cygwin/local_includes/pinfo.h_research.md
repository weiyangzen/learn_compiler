# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/pinfo.h

Purpose: Declares Cygwin process table structures and helpers. It represents shared process metadata, process lookup handles, child/wait bookkeeping, commune queries, and process-state manipulation.

Important APIs/data structures: `commune_result` carries either strings or signal masks. `picom` enumerates commune request types such as command line, cwd/root, fds, environment, siginfo, pipe fhandler, and file path conversion. `_pinfo` stores Cygwin pid, process state, parent/session/group/ctty ids, Windows pid and signal handles, executable name, user/group ids, resource usage, scheduler settings, stop signal, and debuggee hints. `pinfo_minimal` holds shared and process handles. `pinfo` wraps `_pinfo *` with construction, attach/remember, release, wait, exit-code, and ACL methods. `winpids` enumerates process ids and associated `pinfo` objects. `push_process_state` is an RAII flag setter for `myself->process_state`.

Control flow: Callers create or resolve a `pinfo`, inspect `_pinfo` through `operator->`, send commune requests, attach children through `proc_subproc`, wait on process handles, or enumerate with `winpids`. State bits are manipulated atomically.

Dependencies: Includes `<sys/resource.h>` and `thread.h`; references `fhandler_pipe`, `fhandler_termios`, `cygthread`, `_cygtls`, signal types, Windows handles, and process-state constants from `<sys/cygwin.h>`.

Integration points: Signal delivery, wait/child management, `/proc` views, exec/fork, tty foreground checks, resource accounting, and process enumeration all flow through these types.

Risks: `_pinfo` is shared state; layout, size, and synchronization assumptions matter. PID/native-PID confusion is a recurring hazard. Exit code flag bits share a `DWORD`, so callers must mask correctly. Commune responses expose process-owned data and require careful lifetime handling.

Test/build signals: Build should validate thread/signal dependencies. Runtime signals include pid creation/lookup, child attach/remember, wait/exit-code propagation, `/proc` data queries, tty foreground checks, debugged process classification, and fork mmap/shm fixups.
