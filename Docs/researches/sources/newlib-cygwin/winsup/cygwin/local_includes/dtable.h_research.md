# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/dtable.h

## Purpose

`dtable.h` declares Cygwin's file descriptor table and fhandler construction helpers. It manages descriptor slots, fhandler arrays, archetype fhandlers, fork/exec/vfork fixups, duplication, stdio initialization, select hooks, and fd-table sizing.

## Important APIs and Data Structures

- `NOFILE_INCR` defines fd-table growth increments.
- `BFH_OPTS` combines path-conversion flags for building fhandlers.
- `dtable` stores `fhandler_base **fds`, archetype storage, archetype counters, `first_fd_for_open`, fixup-before counters, and public `size`.
- Methods include initialization, fd movement, vfork child/parent fixups, `dup_worker()`, `extend()`, fork/exec fixups, `not_open()`, `find_unused_handle()`, `release()`, std-handle initialization, `dup3()`, `select_*()`, archetype management, and locking.
- `build_fh_dev()`, `build_fh_name()`, and `build_fh_pc()` create fhandlers from devices, names, or `path_conv`.
- `dtable_init()`, `stdio_init()`, global `fdtab`, `getfdtabsize()`, and `setfdtabsize()` expose fd-table lifecycle and sizing.

## Control Flow

Process startup initializes `fdtab` and stdio. Open paths find an unused descriptor, build an appropriate fhandler from path/device conversion, and install it. Duplication paths clone existing fhandlers through `dup_worker()` and `dup3()`. Fork, vfork, and exec paths call the relevant fixup methods to duplicate/close/inherit native handles and repair fhandler state. Select paths delegate readiness setup to the fhandler stored at a descriptor.

## Dependencies

The header depends on `thread.h`, `sync.h`, `fhandler_base`, `path_conv`, `device`, `suffix_info`, `select_stuff`, process locks, and Windows process/handle types used by fixups.

## Integration Points

It integrates POSIX fd semantics with Cygwin fhandler objects, path conversion, device dispatch from `devices.h`, process locking, select, stdio setup, fork/exec inheritance, and public `getdtablesize`/`setdtablesize`-style sizing.

## Risks

Fd-table operations are shared mutable process state and require correct locking through `lock_process::locker`. Fork/exec fixup counters must not get out of sync. Fhandler reference ownership is coordinated with cygheap fd wrappers in `cygheap.h`; leaks or premature deletes can corrupt descriptor behavior. Archetype reuse must match devices correctly.

## Test and Build Signals

Build signals include successful compilation of all fhandler constructors and fd users. Runtime signals include correct open/close/dup/dup3 behavior, descriptor growth, stdio initialization from inherited handles, select readiness, fork/vfork/exec fd inheritance, and no descriptor leaks under stress.
