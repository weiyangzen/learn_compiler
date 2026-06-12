# Research: sources/rust/src/tools/rust-analyzer/crates/vfs/src/loader.rs

## Purpose
This file defines the object-safe interface between the VFS and filesystem loaders. It specifies what to load/watch, how progress and file contents are reported, and helper constructors for common Rust project entry sets.

## Important APIs/Data Structures
`Entry` is either explicit `Files(Vec<AbsPathBuf>)` or recursive `Directories(Directories)`. `Directories` stores allowed extensions plus include and exclude roots. `Config` carries a version, load entries, and indices of watched entries. `LoadingProgress` tracks started/progress/finished. `Message` reports `Progress`, `Loaded`, or `Changed`. `Sender` is a `crossbeam_channel::Sender<Message>`. `Handle` is the object-safe trait with `spawn`, `set_config`, `invalidate`, and `load_sync`.

## Control Flow
`Entry` constructors build standard recursive Rust entry sets: all Rust files except `.git`, local Cargo packages except `.git` and `target`, and dependencies except `.git`, `/tests`, `/examples`, and `/benches`. `Entry::contains_file` and `contains_dir` delegate to `Directories` where applicable. `Directories::contains_file` checks extension first, then include/exclude path logic. `includes_path` selects the longest include prefix and rejects matching excludes at or below that include. `Message` has a custom debug implementation that reports counts instead of dumping file contents.

## Dependencies
The file depends on `paths::{AbsPath, AbsPathBuf}`, `crossbeam-channel`, and standard formatting traits.

## Integration Points
`vfs-notify` implements `Handle` against this contract. rust-analyzer's project loader constructs `Config` values and consumes `Message` streams to populate `Vfs`. The object-safe trait permits dynamic loader implementations.

## Risks
Include/exclude logic is path-prefix based and depends on normalized absolute paths. The dependency constructor excludes `/tests`, `/examples`, and `/benches` relative to base with leading slashes; callers must verify the path-join semantics match the intended roots. `Config.watch` stores indices into `load`, so invalid indices would be a caller bug.

## Test/Build Signals
The `handle_is_dyn_compatible` test verifies trait object compatibility. Additional useful tests would cover include/exclude precedence, extension filtering, standard entry constructors, and message debug output.
