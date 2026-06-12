# Research: sources/newlib-cygwin/winsup/cygwin/pinfo.cc

## Purpose

`pinfo.cc` implements Cygwin process-table support. It creates and opens `_pinfo` shared-memory records, initializes the global `myself` process descriptor, maps Windows process IDs to Cygwin PIDs, tracks process exit and child status notifications, and provides `/proc`-style access to another process's cwd, root, command line, environment, file descriptors, and signal masks.

## Important APIs/Data Structures

Key exported or externally visible entry points include `pinfo_init`, `create_cygwin_pid`, `cygwin_pid`, `cygwin_winpid_to_pid`, `commune_process`, and methods on `pinfo`, `_pinfo`, `pinfo_minimal`, and `winpids`.

Important structures and objects are `pinfo_basic myself_initial`, global `pinfo myself`, `_pinfo` process records stored in `cygpid.*` shared objects, `winpid.*` symbolic links, `pinfo_minimal` inherited process handles, `commune_result`, `siginfo_t` commune payloads, and `winpids` process enumeration arrays.

## Control Flow

Startup initializes `myself`: `pinfo_init` either adopts a spawned process record or calls `myself.thisproc`, assigns pid/session/process group defaults, initializes environment state, sets active/debug flags, and preserves the mapping. `create_cygwin_pid` advances a shared pid source and checks for collisions against existing shared objects.

`pinfo::init` opens or creates the `_pinfo` mapping, handles pid reuse and stale exited records, protects handles, and records whether this object owns the mapping. Exit paths call `pinfo::exit`, terminate runtime subsystems, record resource usage, normalize exit codes, clean forkable DLL state, and terminate the Windows process.

Interprocess queries use the commune path. `_pinfo::commune_request` creates a synchronization object, sends `__SIGCOMMUNE`, reads a pipe response, and releases the target. `commune_process` runs in the target and writes requested data such as cmdline, cwd, root, fd list, serialized `path_conv`, or signal info. Local and non-Cygwin cases bypass commune and read local state or remote PEB process parameters directly.

Child tracking starts in `pinfo::wait`, which launches `proc_waiter`. The waiter reads the process pipe, converts zero or stop notifications to `SIGCHLD` `siginfo_t`, updates process state, and sends signals to the parent. `winpids` enumerates either Cygwin `winpid.*` objects or all Windows processes and builds stable `pinfo` snapshots.

## Dependencies

This file depends on Cygwin process/shared infrastructure from `pinfo.h`, `shared_info.h`, `cygheap.h`, `child_info.h`, `sigproc.h`, `cygtls.h`, `dtable.h`, `fhandler.h`, and `dll_init.h`. It uses NT and Win32 APIs including shared sections, semaphores, process handles, `NtQueryDirectoryObject`, `NtQuerySystemInformation`, `ReadProcessMemory`, and `TerminateProcess`.

It also depends on environment globals (`__argv`, `environ`, `global_progname`), signal globals (`global_sigs`, `sig_send`), mount conversion, terminal state, and handle-protection helpers.

## Integration Points

`pinfo.cc` is central to fork/spawn/exec, wait, `/proc`, signal delivery, terminal control, PID conversion, and resource accounting. `resource.cc` contributes `fill_rusage` and `add_rusage` used during exit. Other runtime pieces use `myself` to obtain uid/gid, pid, pgid, sid, ctty, signal masks, children, and process state.

The commune interface is the integration boundary for process-introspection callers that need data from another live Cygwin process without directly trusting stale shared memory.

## Risks

The implementation is race-sensitive. PID reuse, stale shared mappings, exec transitions, process exit, and child pipe closure are all handled with retries or comments noting unavoidable races. Commune requests rely on signals, pipes, synchronization objects, and timeouts, so target hangs or early exit can produce partial data.

Remote PEB reads for non-Cygwin processes are best-effort and depend on access rights, structure layout, and readable process memory. Snapshotting `pinfo` while a process exits can require keeping process handles open to prevent invalid shared memory.

## Test/Build Signals

Build coverage should compile this file with the process, signal, cygheap, and NT headers because it relies on many internal types and macros. Runtime signals include correct `getpid`/`ps` output, `cygwin_winpid_to_pid` behavior, `/proc/<pid>` cwd/cmdline/environ/fd reads, wait status propagation, SIGCHLD delivery for exit and stop cases, and fork/spawn/exec stress tests that exercise pid reuse and commune failure paths.
