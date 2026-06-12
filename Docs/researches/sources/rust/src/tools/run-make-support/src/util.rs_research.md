# Research: sources/rust/src/tools/run-make-support/src/util.rs

## Purpose
This module contains internal utility functions for command diagnostics and host compiler dynamic-library path setup.

## Important APIs/Data Structures
Important internal APIs include `handle_failed_output`, `verbose_print_command`, and `set_host_compiler_dylib_path`.

## Control Flow
Failed command handling prints command context, status, stdout, stderr, and source line information before panicking. Verbose printing emits commands/output under configured verbosity. Host dylib setup configures environment needed for invoking host rustc/rustdoc binaries.

## Dependencies
It depends on `Command`, environment helpers, std env/path APIs, and process output types.

## Integration Points
`command.rs` calls failed-output and verbose helpers. `rustc.rs` and `rustdoc.rs` call host dylib setup before executing compiler tools.

## Risks
Diagnostic functions may print large outputs. Environment path setup is platform-sensitive and must stay aligned with bootstrap/compiletest variables.

## Test/Build Signals
The most visible signal is clear panic output when a command fails. Successful rustc/rustdoc execution confirms host dylib paths are correct.
