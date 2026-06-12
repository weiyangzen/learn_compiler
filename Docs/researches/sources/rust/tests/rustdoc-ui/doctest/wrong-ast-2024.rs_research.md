# Research: sources/rust/tests/rustdoc-ui/doctest/wrong-ast-2024.rs

## Purpose
This source is a rustdoc doctest extraction and execution test focused on wrong ast 2024. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. The file contains 9 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `doctest`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `fn one`, `fn two`, `fn three`.
Representative first code token: `pub fn one() {}`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 6 fenced code block marker(s) for doctest or link processing. The declared items (`fn one`, `fn two`, `fn three`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are doctest extraction, synthesized test crates, and rustdoc test-runner output.

## Risks
Edition-specific parser behavior can change the expected AST or warning set. Doctest wrapping and temporary working-directory behavior can affect line numbers and output streams.

## Test and Build Signals
Compiletest/rustdoc directives include `edition: 2024`, `compile-flags:--test --test-args=--test-threads=1`, `normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`, `normalize-stdout: ".rs:\d+:\d+" -> ".rs:$$LINE:$$COL"`, `normalize-stdout: "ran in \d+\.\d+s" -> "ran in $$TIME"`, `normalize-stdout: "compilation took \d+\.\d+s" -> "compilation took $$TIME"`, `failure-status: 101`. No inline `//~` diagnostic expectations were found in the source. Documentation contains 6 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 23 lines, giving a compact UI-test surface for golden-output review.
