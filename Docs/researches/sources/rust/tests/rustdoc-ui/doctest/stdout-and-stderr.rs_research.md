# Research: sources/rust/tests/rustdoc-ui/doctest/stdout-and-stderr.rs

## Purpose
This source is a rustdoc doctest extraction and execution test focused on stdout and stderr. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. The file contains 12 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `doctest`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 6 fenced code block marker(s) for doctest or link processing. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are doctest extraction, synthesized test crates, and rustdoc test-runner output.

## Risks
Edition-specific parser behavior can change the expected AST or warning set. Doctest wrapping and temporary working-directory behavior can affect line numbers and output streams.

## Test and Build Signals
Compiletest/rustdoc directives include `edition: 2024`, `compile-flags:--test --test-args=--test-threads=1`, `normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`, `normalize-stdout: "panicked at .+rs:" -> "panicked at $$TMP:"`, `normalize-stdout: "ran in \d+\.\d+s" -> "ran in $$TIME"`, `normalize-stdout: "compilation took \d+\.\d+s" -> "compilation took $$TIME"`, `failure-status: 101`, `rustc-env:RUST_BACKTRACE=0`. No inline `//~` diagnostic expectations were found in the source. Documentation contains 6 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 28 lines, giving a compact UI-test surface for golden-output review.
