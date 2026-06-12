# Research: sources/uclibc-ng/libc/unistd/__exec_alloc.c

## Purpose

Builds only the no-MMU exec allocation helper by including `exec.c` with `L___exec_alloc` defined.

## Important APIs/Data Structures

Defines the selector macro `L___exec_alloc`; the actual API is hidden `__exec_alloc(size_t size, int func)` in `exec.c`.

## Control Flow

The compiler preprocesses `exec.c` and emits only the allocation-cache helper guarded by `L___exec_alloc`.

## Dependencies

Depends on `exec.c` and no-MMU build selection from `Makefile.in`.

## Integration Points

Integrated with `execl`, `execlp`, `execvp`, and `execvpe` no-MMU allocation paths that cannot safely use stack or malloc storage after `vfork`.

## Risks

If built on the wrong configuration it can duplicate or expose unnecessary code; if omitted on no-MMU builds exec wrappers may fail to link.

## Test/Build Signals

Signals are no-MMU builds and exec-family tests that require argv/PATH buffer allocation.
