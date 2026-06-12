# Research: sources/rust/library/std/tests/switch-stdout.rs

## Purpose
This test verifies that the process stdout handle can be switched to a file at the OS-handle level and that `std::io::stdout()` writes follow the switched handle.

## Important APIs/Data Structures
`switch_stdout_to` is implemented separately for Unix with `dup`/`dup2` and for Windows with `GetStdHandle`/`SetStdHandle`. It uses `OwnedFd` or `OwnedHandle` to preserve and restore the original stdout. The test uses `File`, `Read`, `Write`, and `common::tmpdir`.

## Control Flow
The test creates a temp output file, writes and flushes `foo\n` to the original stdout, switches stdout to the file, writes and flushes `bar\n`, restores the original handle, then reads the file and asserts it contains only `bar\n`.

## Dependencies
It depends on Unix or Windows OS handle APIs, standard file I/O, and temp directory helpers. Miri is ignored because the low-level handle operations are unsupported.

## Integration Points
This bridges Rust's buffered stdout handle with process-global OS stdout state. It tests whether writes made through an existing `Stdout` value observe the underlying handle switch.

## Risks
Changing stdout is process-global and unsafe if tests run concurrently. Handle ownership must avoid leaks or double-closes. Platform APIs differ substantially, so each branch has distinct failure modes.

## Test/Build Signals
The exact file-content assertion is the main runtime signal. cfg gates restrict execution to Unix/Windows targets.
