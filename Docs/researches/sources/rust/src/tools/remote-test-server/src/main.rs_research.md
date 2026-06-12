# Research: sources/rust/src/tools/remote-test-server/src/main.rs

## Purpose
This binary is the device-side TCP server for remote test execution. It receives files and execution requests from `remote-test-client`, runs uploaded binaries on the target, streams or batches output, and returns exit status.

## Important APIs/Data Structures
`Config` controls verbosity, sequential execution, batch output, and bind address. `TEST` allocates per-run work directories. Protocol helpers include `recv`, `read_u64`, `create_header`, `my_copy`, `batch_copy`, and `get_status_code`. `RemoveOnDrop` deletes per-test directories.

## Control Flow
`main` parses flags, binds a socket with retries, creates work/tmp directories, and accepts connections. It handles `ping`, `push`, and `run ` commands. `handle_run` reads NUL-delimited args and env vars, serializes file receive and spawn behind a mutex to avoid Unix text-file-busy races, receives support libs and executable, constructs the child command, sets library path and `RUST_TEST_TMPDIR`, forwards stdout/stderr frames, waits for exit, and writes status bytes.

## Dependencies
It uses Rust std only. Unix builds use `PermissionsExt` and `ExitStatusExt` for executable permissions and signal extraction. Platform cfgs cover Android, Windows, UEFI, Apple library paths, and simulator bind behavior.

## Integration Points
It implements the exact protocol expected by `remote-test-client`. Uploaded support libraries are added to the dynamic library search path so remote tests can load dependencies.

## Risks
The server panics on malformed protocol data and many filesystem/process errors. Uploaded filenames are truncated to 50 bytes and can collide. The custom protocol lacks authentication, path sanitization beyond basename transfer, or resource limits. Batch mode writes a zero-length terminator only after non-empty buffers, so empty stream semantics must match client expectations.

## Test/Build Signals
Runtime signals include `starting test server`, `listening on ...`, optional verbose `push`/`run` messages, framed stdout/stderr reaching the client, and matching exit-code/signal propagation.
