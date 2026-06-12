# Research: sources/rust/src/tools/rustfmt/src/test/parser.rs

## Purpose
Tests parser error propagation from crate roots and submodules, especially invalid parser fixtures, unclosed delimiters, and stashed diagnostics.

## Important APIs/Data Structures
Uses `assert_parser_error`, `Session::format`, `Input::File`, `ModuleResolutionError`, `ModuleResolutionErrorKind`, and `ErrorKind::ParseError` matching on `FormatReport` errors.

## Control Flow
The tests invoke rustfmt on parser fixture roots. They assert that invalid submodule parsing surfaces a module-resolution parse error and that direct invalid roots produce parse errors rather than panics or silent success.

## Dependencies
Depends on the parse session, module resolution, `read_config`, and fixtures under `tests/parser`.

## Integration Points
Connects parser diagnostics to rustfmt's formatting report contract. It ensures caller-facing errors are preserved when parsing fails before rewrite logic can run.

## Risks
The exact error wrapping is important: changing parser or module-resolution error kinds can break these tests. Fixtures intentionally contain invalid Rust, so build tooling must run them as rustfmt inputs rather than compile targets.

## Test/Build Signals
Expected signal is `FormatReport::has_errors()` with specific parse error variants. A panic or successful format is a regression.
