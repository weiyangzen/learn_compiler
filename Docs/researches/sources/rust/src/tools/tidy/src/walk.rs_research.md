# Research: sources/rust/src/tools/tidy/src/walk.rs

## Purpose

`walk.rs` centralizes filesystem walking helpers for tidy checks. It provides shared directory filtering, Rust-file filtering, content-reading walkers, no-read walkers, and directory-only traversal.

## Important APIs and Data Structures

Public APIs are `filter_dirs`, `filter_not_rust`, `walk`, and `walk_many`; crate-visible APIs are `walk_no_read` and `walk_dir`. The walkers use `ignore::WalkBuilder` and `ignore::DirEntry`. `filter_dirs` contains the common skip list for vendored tools, submodules, generated/large directories, docs, and build output.

## Control Flow

`walk` delegates to `walk_many` for one path. `walk_many` calls `walk_no_read`, opens each yielded file, reads bytes, skips non-UTF-8 files, and invokes the callback with text contents. `walk_no_read` builds an ignore walker over one or more roots, applies the inverted skip predicate, skips directories and symlinks, and invokes the callback for files. `walk_dir` similarly walks directories and calls back only for directory entries.

## Dependencies

The module depends on `ignore`, `std::fs::File`, `std::io::Read`, path APIs, and the crate-level `t!` macro for contextual panics.

## Integration Points

Most tidy checks use these helpers to get consistent traversal behavior. The skip list affects broad checks such as style, features, PAL, and test hygiene.

## Risks

The shared skip list is global policy: adding or removing paths changes coverage for many checks. `walk_many` silently skips non-UTF-8 file contents, which is suitable for text lints but not binary-file validation. `walk_no_read` ignores symlinks.

## Test and Build Signals

Signals are indirect through every tidy check that walks the tree. Unexpected missing coverage often traces back to `filter_dirs`, `filter_not_rust`, or a check-specific skip predicate.
