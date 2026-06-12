# Research: sources/newlib-cygwin/winsup/cygwin/fcntl.cc

## Purpose

`fcntl.cc` implements the exported `fcntl` syscall wrapper. It validates the descriptor, handles descriptor duplication commands directly through the fd table, and delegates all other commands to the target fhandler's `fcntl` method.

## Important APIs/Data Structures

- Exported APIs: `fcntl` and `_fcntl` alias.
- `cygheap_fdget` safely obtains the descriptor's `fhandler_base`.
- `cygheap->fdtab.dup3` implements `F_DUPFD` and `F_DUPFD_CLOEXEC`.
- `cygheap_fdnew` chooses a new fd at or above the requested lower bound.
- `fhandler_base::fcntl` handles flags, locks, and device-specific commands for default and derived fhandlers.

## Control Flow

`fcntl` begins with `pthread_testcancel`, then enters a structured exception guard. It obtains the fd through `cygheap_fdget`; for lock commands (`F_GETLK` through `F_SETLKW`) it avoids locking the fd table, while for other commands it uses normal guarded lookup.

The function always reads the third vararg as `intptr_t`, matching the platform pointer/long size and Linux-like vararg behavior. For `F_DUPFD` and `F_DUPFD_CLOEXEC`, it validates the requested minimum fd against `OPEN_MAX`, computes `O_CLOEXEC` when needed, and calls `dtable::dup3`. All other commands are dispatched to `cfd->fcntl(cmd, arg)`.

It logs the result and returns `-1` with errno set on validation or delegated failure.

## Dependencies

- Descriptor table and fhandler classes: `dtable.h`, `fhandler.h`, `cygheap`.
- Error and exception handling: `cygerrno.h`, `set_errno`, `__try`/`__except`.
- Thread cancellation: `pthread_testcancel`.
- POSIX fcntl command constants and open flags from included headers.

## Integration Points

- Descriptor duplication integrates with `dtable.cc` and eventually `fhandler_base::dup`.
- Non-dup commands integrate with `fhandler/base.cc`, where default `F_GETFD`, `F_SETFD`, `F_GETFL`, `F_SETFL`, and locking behavior live.
- Lock commands intentionally avoid fd table locking to prevent deadlocks or incorrect serialization around file locking.

## Risks

- Reading every third argument as `intptr_t` is a deliberate ABI compromise; commands expecting narrower or pointer-specific types rely on compatible calling convention behavior.
- The special fd table locking rule for lock commands must stay aligned with command numeric ranges.
- `F_DUPFD` lower-bound handling depends on `cygheap_fdnew((arg) - 1)`, so off-by-one changes in fd allocation helpers would affect behavior.

## Test/Build Signals

- Build signals include command constants and `_fcntl` alias support.
- Runtime tests should cover invalid fd, invalid duplicate lower bounds, `F_DUPFD`, `F_DUPFD_CLOEXEC`, delegated `F_GETFD`/`F_SETFD`, `F_GETFL`/`F_SETFL`, POSIX locks, OFD locks through the fhandler layer, and cancellation points.
