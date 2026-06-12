# Research: sources/newlib-cygwin/winsup/cygserver/bsd_mutex.h

## Purpose
`bsd_mutex.h` declares the BSD-style locking and sleep interface that lets FreeBSD/NetBSD-derived IPC code build inside cygserver. It hides the Win32-backed implementation behind familiar kernel macros such as `mtx_lock`, `mtx_unlock`, `msleep`, and `tsleep`.

## Important APIs/Data Structures
The central data structure is `struct mtx`, containing a Win32 `HANDLE`, a name, a recorded owner `DWORD`, and a lock count used for diagnostics. The header defines compatibility constants including `MTX_DEF`, `MA_OWNED`, `MA_NOTOWNED`, `PZERO`, `PRIO_MASK`, `PDROP`, `PCATCH`, and `PLOCK`. It declares `Giant`, mutex lifecycle routines, assertion helpers, `msleep_init`, `_msleep`, `wakeup`, and `wakeup_all`.

## Control Flow
The macros inject file and line information into lock/unlock/assert paths. `mtx_lock(m)` resolves the current Windows PID through the BSD-adapter `td` object (`td->ipcblk->winpid`), so call sites must be in contexts where `td` exists. `msleep(i,m,p,w,t)` similarly supplies the current `thread` pointer, while `tsleep` passes no mutex.

## Dependencies
This header assumes Win32 types such as `HANDLE` and `DWORD` have been defined by `woutsup.h`/`winlean.h`. It also assumes a `struct thread` shape from `cygserver_ipc.h` at macro expansion sites, even though the header does not include it directly.

## Integration Points
The header is included by `woutsup.h`, making it broadly available to cygserver sources. The imported System V IPC code depends on these macros matching BSD kernel names closely enough to avoid invasive source changes.

## Risks
The macros are context-sensitive and will fail or miscompile if used without a local `td` pointer of the expected type. Because `struct mtx` exposes implementation fields, call sites could theoretically bypass the intended helpers. The constants are compatibility shims and must stay aligned with assumptions in the imported IPC code.

## Test/Build Signals
Any cygserver build using the IPC files validates the declarations. Runtime signals come from IPC operations that exercise lock assertions, blocking waits, signal interruption, timeout behavior, and shutdown wakeups.
