# Research: sources/rustfmt/ci/src/common.rs

## Purpose
Provides shared filesystem and command execution helpers for rustfmt CI modes.

## Important APIs/data structures
Exports `write_file`, `run_command_with_env`, `run_command`, `CommandOutput`, `run_command_with_output_and_env`, and `run_command_with_output`. `CommandOutput` combines stdout/stderr text with a success flag.

## Control flow
The run helpers spawn a command in a requested working directory, optionally with env overrides. Some helpers wait for exit status only, while output helpers collect stdout and stderr and leave success interpretation to callers.

## Dependencies
Uses `std::fs`, `std::process::Command`, `std::ffi::OsStr`, `std::path::Path`, and `HashMap` environment maps.

## Integration points
Called by `build_and_test.rs` and `integration.rs` for all cargo, git, and rustfmt subprocesses.

## Risks
Error messages for failed commands often include only the binary name, not arguments or captured output, which can make CI diagnosis harder. Output helpers concatenate stdout and stderr without preserving stream boundaries.

## Test/build signals
No direct tests are defined here. Behavior is indirectly exercised by CI modes and integration runs.
