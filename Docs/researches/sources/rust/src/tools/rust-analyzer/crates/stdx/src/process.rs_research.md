# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/process.rs

## Purpose
This file reads stdout and stderr from child processes concurrently without pipe deadlocks. It also provides a convenience wrapper that spawns a command and streams complete output lines.

## Important APIs and Data Structures
`streaming_output` consumes `ChildStdout` and `ChildStderr`, invokes line callbacks for each stream, and returns collected byte buffers. `spawn_with_streaming_output` configures pipes, wraps the child in `JodChild`, streams output, waits, and returns `Output`.

## Control Flow
Shared logic accumulates bytes and only calls line callbacks after newline boundaries or EOF. Unix uses nonblocking pipes plus `poll`. Windows uses IO completion ports and overlapped named-pipe reads. wasm panics because processes are unavailable.

## Dependencies
It depends on standard process and IO types, local `JodChild`, Unix `libc`, Windows `miow` and `windows-sys`.

## Integration Points
Command runners can use this to display incremental output while still returning full stdout/stderr for later parsing.

## Risks
Platform implementations use unsafe and OS-specific APIs. The function panics if stdout/stderr are not piped as expected. EOF flushing means a final partial line is still delivered, which callbacks must tolerate.

## Test/Build Signals
Platform CI should cover Unix and Windows compilation. Runtime tests should spawn processes that write interleaved stdout/stderr and large outputs to ensure no deadlocks and correct line delivery.
