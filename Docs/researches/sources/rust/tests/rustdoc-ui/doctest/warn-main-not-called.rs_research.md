# Research: sources/rust/tests/rustdoc-ui/doctest/warn-main-not-called.rs

## Purpose
This source is a rustdoc doctest extraction and execution test focused on warn main not called. The file contains 13 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `doctest`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 4 fenced code block marker(s) for doctest or link processing. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are doctest extraction, synthesized test crates, and rustdoc test-runner output.

## Risks
Doctest wrapping and temporary working-directory behavior can affect line numbers and output streams.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `compile-flags:--test --test-args --test-threads=1`, `normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`. No inline `//~` diagnostic expectations were found in the source. Documentation contains 4 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 24 lines, giving a compact UI-test surface for golden-output review.
