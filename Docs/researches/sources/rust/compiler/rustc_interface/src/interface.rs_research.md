# Research: sources/rust/compiler/rustc_interface/src/interface.rs

## Purpose
This file implements the high-level compiler interface: configuration parsing, session construction, codegen backend setup, global thread-pool execution, and panic-time query-stack printing. It is the main entry point used by compiler drivers to run rustc.

## Important APIs/Data Structures
`Compiler` bundles `Session`, codegen backend, optional query overrides, current global context handle, and jobserver proxy. `Config` carries command-line options, cfg/check-cfg strings, input/output paths, callbacks, lint caps, extra symbols, backend factory, and internal-feature flag. `parse_cfg`, `parse_check_cfg`, `initialize_checked_jobserver`, `run_compiler`, and `try_print_query_stack` are the central functions.

## Control Flow
`parse_cfg` parses each command-line cfg string as a meta item and emits fatal diagnostics for malformed keys or values. `parse_check_cfg` parses `cfg(...)` specifications, updates exhaustive-name/value behavior, and fills expected cfg names and values. `run_compiler` enables thread-safe mode, initializes jobserver support, installs callbacks, builds target config and source map inputs, enters the global thread pool, builds a `Session`, creates and initializes the codegen backend, constructs cfg and check-cfg state, invokes user callbacks for parse session, state tracking, lints, and backend setup, then constructs `Compiler` and runs the caller closure. It always finishes diagnostics, aborts on emitted errors after normal closure return, flushes delayed bugs, resumes panics, and drops the compiler under profiling. `try_print_query_stack` prints the current query stack from TLS during panic handling.

## Dependencies
The file depends on AST parsing, codegen backend traits, data-structure jobserver support, diagnostics, lint store, `rustc_middle` global context/TLS utilities, parser configuration, query stack printing, session configuration, source maps, and local `util`.

## Integration Points
`rustc_driver` and other frontends enter compilation through `run_compiler`. The `Config` callbacks let drivers customize parse sessions, dependency tracking, lint registration, query providers, and codegen backend construction. Query-stack printing integrates with panic hooks.

## Risks
Initialization order matters: callbacks, jobserver, source map globals, session creation, lint store setup, codegen backend initialization, and cfg/check-cfg filling all have dependencies. Error handling must finish diagnostics even through panics. Parser validation for `--cfg` and `--check-cfg` is user-facing and shell-escaping-sensitive.

## Test/Build Signals
Signals include rustc driver integration tests, command-line cfg/check-cfg UI tests, custom codegen backend tests, lint registration tests, panic query-stack tests, and full bootstrap. The file contains no local unit tests in the listed subset.
