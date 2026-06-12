# Research: sources/rust/tests/rustdoc-ui/doctest/run-directory.rs

## Purpose
This source is a rustdoc doctest extraction and execution test focused on run directory. The file contains 9 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `doctest`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`.
Attributes shape the test surface: `#[cfg(correct)`, `#[cfg(incorrect)`.
Representative first code token: `#[cfg(correct)]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 4 fenced code block marker(s) for doctest or link processing. The declared items (`fn foo`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are doctest extraction, synthesized test crates, and rustdoc test-runner output.

## Risks
Doctest wrapping and temporary working-directory behavior can affect line numbers and output streams.

## Test and Build Signals
Compiletest/rustdoc directives include `revisions: correct incorrect`, `check-pass`, `[correct]compile-flags:--test --test-run-directory={{src-base}}`, `[incorrect]compile-flags:--test --test-run-directory={{src-base}}/coverage`, `normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#[cfg(correct)`, `#[cfg(incorrect)`. Documentation contains 4 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 23 lines, giving a compact UI-test surface for golden-output review.
