# Research: sources/newlib-cygwin/winsup/cygwin/flock.cc

## Purpose
Implements Cygwin advisory and mandatory file locking: POSIX `fcntl` byte-range locks, open-file-description locks, BSD `flock`, `lockf`, and Windows mandatory locks for disk files. The source translates Unix lock semantics onto NT named objects and file locks while preserving fork/exec cleanup behavior.

## Important APIs/Data Structures
`lockf_t` models a single lock range, owner id, lock flavor flags, Windows owner pid, version, and associated event object. `inode_t` groups locks per `(dev, ino)` and owns the NT directory/mutex used to coordinate cross-process lock state. Public entry points include `flock`, `lockf`, `fhandler_base::lock`, `fhandler_base::del_my_locks`, `fixup_lockf_after_exec`, and `fhandler_disk_file::mand_lock`.

## Control Flow
`flock` and `lockf` validate user arguments, obtain an fd handler, convert requests into `struct flock`, and dispatch to either advisory `lock` or mandatory `mand_lock`. `fhandler_base::lock` normalizes offsets, creates an `inode_t`, allocates a requested `lockf_t`, and calls `lf_setlock`, `lf_clearlock`, or `lf_getlock`. `lf_setlock` repeatedly searches for blocking overlaps, waits on lock events or process handles for blocking requests, checks deadlock cases, and merges/splits local ranges. Cleanup paths delete or signal lock event objects and drop unused inode records.

## Dependencies
The file depends on Cygwin fd tables, process state, TLS, security descriptors, path and fhandler internals, `cygheap`, `pinfo`, NT native APIs, and Windows synchronization primitives. `allow_others_to_sync` manipulates the current process DACL so other processes can wait on lock-owner process handles.

## Integration Points
File handlers call `del_my_locks` during close, fork fixup, and exec fixup. `fixup_lockf_after_exec` relabels POSIX lock objects when exec changes the Windows pid behind a Cygwin process. Mandatory locking integrates with `fhandler_disk_file` and `NtLockFile`/`NtUnlockFile`; advisory locking integrates with `fcntl`, `flock`, and `lockf` syscall surfaces.

## Risks
The implementation is sensitive to off-by-one byte ranges, lock splitting, EOF ranges, object naming format, and handle lifetime. Cross-process waits rely on event objects and process synchronization permissions; missed signaling can deadlock blocking `F_SETLKW`. `MAX_LOCKF_CNT` constrains lock list growth, so changes to split/merge logic must preserve count accounting.

## Test/Build Signals
Useful signals are Cygwin lock tests covering POSIX/OFD/BSD interaction, fork/exec close-on-exec behavior, blocking locks interrupted by signals, deadlock detection, negative length ranges, EOF-relative locks, and mandatory locks on disk files. Build coverage must include C++ compilation against NT native declarations and fhandler class declarations.
