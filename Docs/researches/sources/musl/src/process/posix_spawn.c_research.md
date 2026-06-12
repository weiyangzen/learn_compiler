# Research: sources/musl/src/process/posix_spawn.c

## Purpose
Implements the core `posix_spawn` engine, applying spawn attributes and file actions in a child context before executing the target program. The source is 219 lines and belongs to the `process` portion of the requested subset.

## Important APIs/data structures
- `posix_spawn`: `int posix_spawn(pid_t *restrict res, const char *restrict path, const posix_spawn_file_actions_t *fa, const posix_spawnattr_t *restrict attr, char *const argv[restrict], char *const envp[restrict])`.
- Internal helpers: `__sys_dup2`, `child`.
- Data structures declared or shaped here: `args`, `sigaction`, `fdop`.
- Important macros/constants: `_GNU_SOURCE`.
- ABI/error constants referenced: `POSIX_SPAWN_RESETIDS`, `POSIX_SPAWN_SETPGROUP`, `POSIX_SPAWN_SETSID`, `POSIX_SPAWN_SETSIGDEF`, `POSIX_SPAWN_SETSIGMASK`.

## Control flow
- Control flow includes about 32 visible branch/loop constructs, 3 returns, and 12 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- Cancellation state or cancellation-aware syscalls are visible, making thread-cancellation boundaries part of the control-flow contract.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.
- The spawn path prepares a child stack/context, applies attributes and file actions in the child side, reports setup errors through a pipe, and only then completes in the parent.

## Dependencies
- Included headers: `<spawn.h>`, `<sched.h>`, `<unistd.h>`, `<signal.h>`, `<fcntl.h>`, `<errno.h>`, `<sys/wait.h>`, `"syscall.h"`, `"lock.h"`, `"pthread_impl.h"`, `"fdop.h"`.
- Observable helper/library calls: `__syscall`, `pthread_setcancelstate`, `pthread_sigmask`, `read`, `close`, `posix_spawn`, `waitpid`.
- Kernel syscalls referenced by name: `SYS_chdir`, `SYS_close`, `SYS_dup`, `SYS_dup2`, `SYS_dup3`, `SYS_fchdir`, `SYS_fcntl`, `SYS_getgid`, `SYS_getuid`, `SYS_setgid`, `SYS_setpgid`, `SYS_setsid`, `SYS_setuid`, `SYS_write`.
- I/O or kernel-facing calls present: `read`, `close`.

## Integration points
- Calls other symbols in this listed subset such as `waitpid` from `sources/musl/src/process/waitpid.c`.
- Integrates with libc process-control APIs and the kernel process/syscall ABI; shell, spawn, and test harness code rely on these wrappers for child creation and status collection.

## Risks
- Process code is sensitive to async-signal-safety, cancellation state, file-descriptor inheritance, signal masks, and architecture-specific syscall ABI details.
- Syscall ABI changes, time64 fallbacks, or architecture register conventions can silently break compatibility if prototypes and argument widening are changed.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Fork/spawn/exec paths must avoid unsafe operations in child contexts and must preserve close-on-exec, signal-mask, and file-action ordering semantics.

## Test/build signals
- Build signal: compiling `sources/musl/src/process/posix_spawn.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`POSIX_SPAWN_RESETIDS`, `POSIX_SPAWN_SETPGROUP`, `POSIX_SPAWN_SETSID`, `POSIX_SPAWN_SETSIGDEF`, `POSIX_SPAWN_SETSIGMASK`) through success and failure cases.
- Runtime signal: process tests should verify success, failing execs, signal masks/defaults, descriptor actions, wait statuses, and architecture-specific syscall availability where relevant.
