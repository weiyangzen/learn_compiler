# Research: sources/rust/src/build_helper/src/fs/mod.rs

## Purpose

This module provides filesystem deletion helpers for bootstrap and tools, including not-found-tolerant removal and recursive removal that also handles files and symlinks.

## Important APIs and Data Structures

Public APIs are `ignore_not_found`, `recursive_remove`, and `remove_and_create_dir_all`. Internal `try_remove_op_set_perms` retries a failed file removal after clearing readonly permissions. `recursive_remove` is `#[track_caller]` and uses a small retry loop for transient failures.

## Control Flow

`recursive_remove` reads symlink metadata, treats missing paths as success, decides whether the entry is directory-like, removes directories with `remove_dir_all`, removes files/symlinks with `remove_file`, retries transient errors, and clears readonly permissions on permission-denied file removals. `remove_and_create_dir_all` composes removal then directory creation.

## Dependencies

It depends on `std::fs`, `std::io`, path metadata, platform cfgs for Windows symlink directory detection, and short sleeps for retry backoff.

## Integration Points

Bootstrap cleanup, tool output preparation, and tests can use these helpers instead of open-coded deletion. The module is a candidate replacement for older bootstrap `rm_rf`-style cleanup logic.

## Risks

The comments explicitly note race/TOCTOU limitations. Recursive deletion is high impact if passed the wrong path. Windows readonly and symlink semantics are subtle, and retrying can hide transient filesystem interference but not logical path mistakes.

## Test and Build Signals

Signals are passing `fs` unit tests across Unix and Windows, successful cleanup of files, directories, readonly files, symlinks, and missing paths, and no accidental traversal through symlink targets.
