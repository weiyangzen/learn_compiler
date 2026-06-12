# Research: sources/rust/src/tools/rust-analyzer/crates/vfs-notify/src/lib.rs

## Purpose
This file implements `vfs::loader::Handle` using `walkdir` for initial loading and `notify` for live file events. It runs an actor on a worker thread that receives config/invalidate messages and sends loaded/changed/progress messages back to the VFS client.

## Important APIs/Data Structures
`NotifyHandle` is the public handle with a message `Sender` and worker thread. Internal `Message` has `Config` and `Invalidate`. `NotifyActor` stores the outgoing loader sender, watched file entries, watched directory entries, seen paths, and an optional `RecommendedWatcher` plus event receiver. `Event` wraps either control messages or notify events. Helpers include `load_entry`, `watch`, `read`, `log_notify_error`, and `path_might_be_cyclic`.

## Control Flow
`NotifyHandle::spawn` starts the actor thread. `set_config` sends a new loader config; the actor drops any previous watcher, optionally creates a new watcher, clears watched state, emits started progress, loads entries in parallel with `rayon`, emits `Loaded` and progress messages, then installs watches and emits finished progress. `invalidate` synchronously rereads one path and emits `Changed`. Notify events are filtered to create/modify/remove/open events, converted to absolute UTF-8 paths, de-duplicated through `seen_paths`, checked against watched entries, read or marked deleted, and emitted as `Changed`.

## Dependencies
The file depends on `crossbeam_channel`, `notify`, `walkdir`, `rayon`, `paths`, `rustc_hash`, `stdx` thread helpers, `tracing`, and `vfs::loader` types.

## Integration Points
This is the filesystem-backed implementation of the abstract VFS loader. It integrates with `vfs::loader::Config`, `Entry`, and `Directories` for scan/watch boundaries and sends `loader::Message` values consumed by the VFS owner. It also works around FUSE behavior by treating first-time access events as possible new files.

## Risks
The source comment says file watching is untested and probably buggy. Platform differences in `notify`, path UTF-8 conversion failures, symlink cycles not caught by the simple heuristic, and race conditions between metadata reads and file deletion can all affect correctness. `expect("path is absolute")` assumes notify paths are absolute after UTF-8 conversion. Parallel loading sends messages from worker closures, so downstream ordering must tolerate concurrent entry completion.

## Test/Build Signals
Compilation verifies trait compatibility. Stronger signals require tests for `path_might_be_cyclic`, directory include/exclude filtering through `load_entry`, invalidate behavior, remove events producing `None`, and platform integration tests for create/modify/remove/open events. Manual editor usage is also a practical signal because file watching is environment-sensitive.
