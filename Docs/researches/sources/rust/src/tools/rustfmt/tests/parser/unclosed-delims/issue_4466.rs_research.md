# Research: sources/rust/src/tools/rustfmt/tests/parser/unclosed-delims/issue_4466.rs

## Purpose
Parser regression fixture for rustfmt. The file intentionally exercises parse errors, stashed diagnostics, unclosed delimiters, or invalid submodule loading.

## Important APIs/Data Structures
The Rust surface is intentionally small or invalid; any functions/modules are less important than the parser diagnostic shape. First lines: `fn main() {
    if true {
        println!("answer: {}", a_func();`.

## Control Flow
Parser tests run rustfmt on the root file. The parser attempts to build an AST, rustfmt captures parse diagnostics into `FormatReport`, and tests assert the error is surfaced rather than hidden or converted to a panic.

## Dependencies
Depends on rustfmt parser/session code and the paired root or submodule fixture paths.

## Integration Points
Integrates with `src/test/parser.rs`, especially assertions around `ErrorKind::ParseError` and `ModuleResolutionErrorKind::ParseError`.

## Risks
Because invalid syntax is intentional, automated cleanup or compiling fixtures directly can break the test intent. Diagnostic representation changes may require updates to the test expectations.

## Test/Build Signals
Expected signal is a controlled parser error in rustfmt tests, not successful compilation.
