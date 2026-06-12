# Research: sources/rust/src/tools/remote-test-client/src/main.rs

## Purpose
This binary is the host-side client for remote/emulated Rust tests. It can start an emulator, push artifacts to a remote server, and request execution of a test binary while relaying output and exit status.

## Important APIs/Data Structures
Environment constants are `TEST_DEVICE_ADDR`, `TEST_DEVICE_CONNECT_TIMEOUT_SECONDS`, and default `127.0.0.1:12345`. Commands are `spawn-emulator`, `push`, `run`, and `help`. The custom protocol sends 4-byte operation tags, NUL-delimited args/env vars, filenames plus big-endian file lengths, 9-byte stdout/stderr frames, and a 5-byte exit-status record.

## Control Flow
`main` dispatches subcommands. `spawn_emulator` either uses an existing remote address, starts Android via `adb`, or creates a QEMU rootfs and launches target-specific QEMU, then polls for `ping`/response until timeout. `push` sends one file and waits for `ack `. `run` uploads args, filtered environment variables, support libraries, and the executable, then reads framed stdout/stderr until both streams close and exits with the remote status.

## Dependencies
It uses only Rust std: filesystem, TCP streams, process spawning, thread sleeping, and path handling. External runtime tools include `adb`, `cpio`, `dd`, `mkfs.ext4`, and target-specific `qemu-system-*` binaries.

## Integration Points
Pairs directly with `remote-test-server/src/main.rs`. `run-make-support` can invoke it through `REMOTE_TEST_CLIENT`. Compiletest/cargo runner usage depends on the executable path being the last required `run` parameter.

## Risks
Argument parsing uses `unwrap` heavily and panics on malformed input. Filename transfer trusts basename UTF-8. Emulator image generation shells out to fixed paths such as `/tmp/Image` and `/tmp/bbl`. The custom protocol has no authentication or length sanity limits.

## Test/Build Signals
The integration tests assert help output and a one-second timeout failure. Runtime success signals are `done pushing ...`, `uploaded ..., waiting for result`, remote output forwarding, and matching process exit code/signal behavior.
