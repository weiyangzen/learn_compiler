# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/tests.rs

## Purpose
Defines lexer and parser snapshot test harnesses for the parser crate.

## Important APIs/Data Structures
Tests `lex_ok`, `lex_err`, `parse_ok`, `parse_err`; helpers `parse`, `lex`, `infer_edition`, `TestCase::list`, `run_and_expect_no_errors`, and `run_and_expect_errors`.

## Control Flow
The harness enumerates `.rs` files in fixture directories, lexes or parses them, renders token/tree output with errors, and compares against adjacent expected files via `expect_file!`.

## Dependencies
Depends on `expect-test`, `LexedStr`, `TopEntryPoint`, `Edition`, filesystem APIs, and `shortcuts::intersperse_trivia`.

## Integration Points
Used by generated runner modules and hand-written entry-point tests. It is the authoritative signal for parser fixture behavior.

## Risks
Fixture discovery only looks for `.rs` files and expects matching snapshot extensions, so missing snapshots or edition directives can silently shape coverage. Error-position rendering depends on lexer byte offsets.

## Test/Build Signals
Running parser crate tests exercises this harness; failures include snapshot diffs, unexpected/missing errors in ok/err directories, or incomplete text consumption assertions.
