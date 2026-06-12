# Research: sources/rust/library/std/tests/pipe_subprocess.rs

## Purpose
This executable-style test verifies that `std::io::pipe` can connect a child process's stdout to a parent-side reader.

## Important APIs/Data Structures
The test uses `std::io::pipe`, `Read::read_to_string`, `env::current_exe`, `process::Command`, environment variable `I_AM_THE_CHILD`, and process stdout redirection.

## Control Flow
`main` runs only on supported Unix/Windows non-Miri, non-Emscripten targets. If `I_AM_THE_CHILD` is set, `child()` prints `Heloo,`. Otherwise `parent()` creates a pipe, spawns the current executable with child mode and stdout set to the pipe writer, reads the pipe reader into a string, and asserts the output is `Heloo,\n`.

## Dependencies
It depends on process spawning, anonymous pipes, environment variables, and standard I/O traits. Unsupported targets compile an empty `main` body due to cfg.

## Integration Points
The file integrates `Command` stdio plumbing with the newer `std::io::pipe` API and current-executable self-spawning.

## Risks
Process spawning and pipe handles are target-sensitive. The test must close/drop handles correctly so `read_to_string` observes EOF. The child mode is selected by environment variable, so inherited environment behavior matters.

## Test/Build Signals
The parent asserts child exit success and exact captured stdout. On unsupported targets the meaningful test body is cfg-disabled.
