# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/command.rs

## Purpose
This file provides utilities for running external cargo-like commands, streaming stdout/stderr, parsing JSON lines, and managing process cancellation.

## Important APIs/Data Structures
`JsonLinesParser<T>` abstracts line-to-message parsing plus EOF output. `CommandActor<T>` owns parser, sender, and child stdout/stderr and performs streaming parsing. `JodGroupChild` is a join-on-drop process wrapper that kills and waits for the child. `CommandHandle<T>` owns the child, parser thread, command metadata, and lifecycle methods `spawn`, `cancel`, `join`, and `has_exited`.

## Control Flow
`CommandHandle::spawn` configures piped stdout/stderr and null stdin, wraps the child in a Unix process session or Windows job object, spawns the process, takes its output pipes, and starts a worker thread running `CommandActor::run`. The actor streams both outputs line by line, optionally mirrors them to files, tries to parse each line, sends parsed messages through a channel, and accumulates parse errors. `join` waits for the child and parser thread and reports failure only when the process failed and no valid messages were read.

## Dependencies
It depends on `crossbeam_channel`, `process-wrap`, `stdx::process::streaming_output`, `paths::Utf8PathBuf`, and standard process/I/O APIs.

## Integration Points
This utility supports rust-analyzer workflows that run Cargo, rustc, tests, or discover commands while consuming JSON output incrementally. Process groups/job objects let higher-level code cancel command trees more reliably.

## Risks
`Drop` always attempts to kill the child, so ownership/lifetime must be clear to avoid terminating still-needed work. Parser sends use `unwrap`, so a disconnected receiver can panic the actor thread. Output-file directory creation appears to call `create_dir_all` on the provided path itself before creating `stdout` and `stderr` within it, so callers must pass a directory path.

## Test/Build Signals
There are no local tests in this file. Observable signals are parsed channel messages, optional captured stdout/stderr files, join success/failure, and process cancellation behavior.
