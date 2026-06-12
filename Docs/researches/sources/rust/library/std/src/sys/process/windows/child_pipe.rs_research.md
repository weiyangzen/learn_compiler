# Research: sources/rust/library/std/src/sys/process/windows/child_pipe.rs

## Purpose
Implements child pipe handles and output collection for Windows with overlapped parent-side I/O and child-compatible synchronous handles.

## Important APIs and Data Structures
Defines `ChildPipe`, `Pipes`, `child_pipe`, `spawn_pipe_relay`, `read_output`, `AsyncPipe`, and `State`. `ChildPipe` wraps a Windows `Handle` and supports read/write methods plus conversion through `IntoInner` and `FromInner`.

## Control Flow
`child_pipe` opens the named pipe filesystem once, creates an anonymous named pipe with overlapped access for the parent side, and opens the child side synchronously with optional inheritability. `spawn_pipe_relay` clones a source pipe, creates a fresh pipe pair, and starts a thread copying data between them. `ChildPipe::read` and `write` synchronize `ReadFileEx` and `WriteFileEx` through alertable I/O callbacks. `read_output` schedules overlapped reads for stdout and stderr, waits for either event, and drains the remaining pipe after EOF.

## Dependencies
Uses NT APIs `NtOpenFile`, `NtCreateNamedPipeFile`, Win32 overlapped I/O, events, `WaitForMultipleObjects`, and handle helpers.

## Integration Points
Used by `windows.rs` for `Stdio::MakePipe`, `Stdio::Pipe`, child stream handles, and `Command::output`.

## Risks
Overlapped I/O requires buffer and `OVERLAPPED` pointers to remain valid until completion. `Drop` cancels pending I/O and leaks buffers only if needed for memory safety. Concurrent use of the same overlapped handle is called out as questionable.

## Test and Build Signals
`windows/tests.rs::overlapped_handle_fallback` checks that asynchronous pipe reads work when completion is not immediate.
