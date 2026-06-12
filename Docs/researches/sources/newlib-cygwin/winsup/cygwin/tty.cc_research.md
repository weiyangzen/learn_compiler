# Research: sources/newlib-cygwin/winsup/cygwin/tty.cc

## Purpose
This file implements Cygwin tty/pty allocation and small tty management helpers. It exposes POSIX pseudo-terminal entry points, initializes the shared tty list, finds available pty slots, manages tty liveness events/mutexes, and provides foreground/native-process helpers.

## Important APIs/data structures
- Exported APIs include `getpt`, `posix_openpt`, `grantpt`, `unlockpt`, `revoke`, and `ttyslot`.
- Core methods include `tty_list::init_session`, `tty::init_session`, `tty_list::attach`, `connect`, `init`, `allocate`, `tty::not_allocated`, `exists`, `slave_alive`, `open_mutex`, `open_inuse`, `create_inuse`, `get_event`, `init`, `wait_fwd`, and `nat_fg`.
- `tty_list::mutex` is a named process-shared Windows mutex protecting tty slot search/allocation.
- `tty` state fields initialized here include session/process ids, console flags, pseudo-console flags, forwarding state, code pages, native pipe state, signal/discard flags, and pty input state.

## Control flow
- `getpt` and `posix_openpt` open `/dev/ptmx`; `grantpt` and `unlockpt` validate the fd and otherwise no-op; `revoke` is not implemented.
- Session initialization creates/protects the named tty-list mutex and may collect debugger fd information.
- `tty_list::init` initializes all tty slots with pty slave device numbering. `allocate` locks the tty list, scans all slots, and selects the first one for which `not_allocated` can create the master-side pipe name.
- `tty::exists` inverts `not_allocated`: if pipe creation fails, the pty exists; if creation succeeds, it closes the temporary handles and reports non-existence.
- `create_inuse`, `open_inuse`, and `slave_alive` manage/check named events representing slave-side liveness.
- `wait_fwd` waits for pseudo-console forwarding to drain using a short polling loop. `nat_fg` scans Windows pids and returns true if a foreground non-Cygwin process or gdb inferior owns the terminal pgid.

## Dependencies
- Depends on Cygwin device parsing, fhandler pty/pipe code, shared-name generation, security attributes, process info, cygheap fd table, and `shared_info`.
- Uses Win32 synchronization and handle APIs: `CreateMutex`, `WaitForSingleObject`, `ReleaseMutex`, `CreateEvent`, `OpenEvent`, `OpenMutex`, `CloseHandle`, and `GetTickCount64`.
- Uses constants/macros such as `NTTYS`, `DEV_PTYS_MAJOR`, `TTY_SLAVE_ALIVE`, `CTTY_IS_VALID`, `iscons_dev`, and `fhandler_pty_common::pipesize`.

## Integration points
- `/dev/ptmx` opening is the external pty allocation entry point used by POSIX callers.
- Pty fhandlers rely on these helpers to allocate slots, test existing ptys, coordinate master/slave liveness, and manage shared named objects.
- Process/job-control behavior integrates with `myself->ctty`, `cygheap->ctty`, `winpids`, and foreground non-Cygwin process detection.

## Risks
- Pty existence is inferred by trying to create a named pipe; permission failures or stale handles can look like allocated ptys.
- `grantpt` and `unlockpt` are validation-only, so callers expecting Unix permission changes rely on Cygwin's different pty security model.
- `lock_ttys::release` does not check `release_me`; callers must avoid releasing when acquisition failed.
- `wait_fwd` is timing-sensitive and uses polling around pseudo-console forwarding state.
- Many helpers depend on exact shared object names; incompatible name changes would break cross-process tty coordination.

## Test/build signals
- Build should verify pty fhandler declarations, shared security globals, and process scanning APIs are present.
- Tests should cover `/dev/ptmx` allocation, repeated slot allocation under concurrency, invalid fd handling for `grantpt`/`unlockpt`, `ttyslot` with no controlling tty and console tty, slave liveness events, and native foreground process detection.
