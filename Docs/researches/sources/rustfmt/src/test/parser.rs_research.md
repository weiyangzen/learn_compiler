# Research: sources/rustfmt/src/test/parser.rs

## Purpose
This module verifies that parser failures are surfaced safely through rustfmt's session API. It covers parse errors in submodules, parser-creation failures, unclosed delimiters, and stashed diagnostics that historically risked panics or hidden errors.

## Important APIs/Data Structures
- `assert_parser_error(filename)` runs formatting and asserts `session.has_parsing_errors()`.
- `ModuleResolutionError` and `ModuleResolutionErrorKind::ParseError { file }` are matched for submodule parse failures.
- `ErrorKind::ModuleResolutionError` is the expected top-level error class when an invalid submodule is encountered during resolution.

## Control Flow
The submodule test formats a valid entry file that declares an invalid child module, expects `Session::format` to return a module-resolution error, and validates both module name and child file path. The remaining tests call `assert_parser_error`, which formats a single file, unwraps the session result, and checks the parser-error flag retained on the session.

## Dependencies
The module uses `read_config`, `Session`, `Input`, parser/module error types from `crate::modules`, and parser fixtures under `tests/parser`. It relies on standard IO and path handling only for test setup.

## Integration Points
These tests connect parser diagnostics to formatter execution and module resolution. They ensure parse failures propagate through `Session` in ways that higher-level test harnesses and CLI callers can observe.

## Risks
Some tests expect `Session::format` to return `Ok` while setting parsing-error state; others expect an error result. A change in parser error semantics could break tests even if diagnostics are still emitted. The submodule assertion is also tied to exact relative fixture paths.

## Test/Build Signals
Passing tests indicate parse errors are reported without panics and with stable error classification. Failures point to regressions in parser diagnostic propagation, module-resolution error wrapping, or fixture path selection.
