# Research: sources/rust/library/std/src/sys/fs/windows/remove_dir_all.rs

## Purpose
Implements a race-aware, symlink-safe Windows `remove_dir_all` traversal for deleting directory trees without following attacker-controlled reparse points.

## Important APIs/Data Structures
Important pieces are `nt_open_file`, `open_link_no_reparse`, `open_dir`, `delete`, `retry`, and `remove_dir_all_iterative`. It uses `DirBuff`/`DirBuffIter` from the parent module and tracks an explicit directory stack.

## Control Flow
The algorithm opens children relative to their parent with `NtOpenFile`, `OBJ_DONT_REPARSE` when supported, and `FILE_OPEN_REPARSE_POINT`. It walks depth-first with a stack, deletes files immediately, descends into directories only after opening them safely, and retries transient sharing or not-empty failures before deleting each directory by opening an empty relative name.

## Dependencies
Depends on `File`, raw handle conversion, `DirBuff`, `WinError`, `UnicodeStrRef`, `NtOpenFile`, `RtlNtStatusToDosError`, atomics for the `OBJ_DONT_REPARSE` capability cache, and `thread::yield_now` for bounded retry spinning.

## Integration Points
Called by `windows.rs::remove_dir_all` after the root is opened with no-follow flags and verified as a directory. It is security-critical for `std::fs::remove_dir_all` on Windows.

## Risks
Risks include reparse point traversal regressions, race handling around `DELETE_PENDING`, relying on OS support for `OBJ_DONT_REPARSE`, bounded retry flakiness under heavy concurrent deletion, and correctly consuming handles so delete dispositions take effect quickly.

## Test/Build Signals
Signals include Windows recursive deletion tests, symlink/junction safety tests, CVE-2022-21658 regression coverage, and stress tests with concurrent deletion or readonly children.
