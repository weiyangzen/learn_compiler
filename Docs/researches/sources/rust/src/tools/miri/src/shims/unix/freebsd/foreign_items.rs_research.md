# Research: sources/rust/src/tools/miri/src/shims/unix/freebsd/foreign_items.rs

## Purpose
This file provides FreeBSD-specific foreign-item dispatch that is not covered by the generic Unix dispatcher. It handles FreeBSD pthread naming behavior, thread IDs, CPU-set affinity, `_umtx_op`, versioned file symbols, errno access, and FreeBSD's `__xuname`.

## Important APIs and Data Structures
`is_dyn_sym` currently returns `false` for all FreeBSD-specific dynamic symbols.

`EvalContextExt::emulate_foreign_item_inner` matches FreeBSD-only symbol names and writes results into the Miri destination. It imports `super::sync::EvalContextExt` to route `_umtx_op` into the FreeBSD synchronization shim.

Important symbol groups include `pthread_setname_np`, `pthread_getname_np`, `pthread_getthreadid_np`, `cpuset_getaffinity`, `_umtx_op`, `stat@FBSD_1.0`, `lstat@FBSD_1.0`, `fstat@FBSD_1.0`, `readdir@FBSD_1.0`, `__error`, `__xuname`, and the std-only `pthread_attr_get_np` stub.

## Control Flow
The dispatcher reads and validates arguments with lenient or exact signature checks, then delegates to existing generic helpers where possible. Thread naming uses Miri's common pthread-name helpers but follows FreeBSD behavior: no practical set-name length limit and get-name truncation semantics.

`cpuset_getaffinity` only supports the current thread identified with id `-1`, `CPU_LEVEL_WHICH`, and `CPU_WHICH_PID`. It validates null pointers and reports `ERANGE` when the output set is too small for the configured CPU count.

Versioned file symbols call the generic `stat`, `lstat`, `fstat`, and `readdir` helpers. `__error` returns the guest errno location, and `__xuname` delegates to the generic `uname` helper with a size argument.

## Dependencies
This file depends on generic Unix shims for file metadata, directory reading, thread naming, CPU affinity storage, errno storage, and uname. It depends directly on `freebsd/sync.rs` for `_umtx_op`.

## Integration Points
`unix/foreign_items.rs` delegates here when the target OS is FreeBSD. The generic `sched_getaffinity`/`sched_setaffinity` support also covers FreeBSD for the POSIX-like names, while this file handles FreeBSD's lower-level `cpuset_getaffinity` API.

## Risks
Only a narrow `cpuset_getaffinity` subset is modeled; other valid FreeBSD levels, selectors, and ids are unsupported. FreeBSD symbol versioning can be fragile because libc may introduce additional versioned aliases. Thread naming and `__xuname` behavior are modeled from observed libc behavior but are not full kernel emulations.

## Test and Build Signals
Relevant tests include FreeBSD-target Miri tests for std startup, thread naming, CPU affinity queries, directory iteration, stat aliases, errno access, and futex-like synchronization through `_umtx_op`. Build signals are mostly target libc constant availability and successful import of the FreeBSD sync extension trait.
