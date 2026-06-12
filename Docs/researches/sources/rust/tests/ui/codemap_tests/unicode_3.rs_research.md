# Research: sources/rust/tests/ui/codemap_tests/unicode_3.rs

## Purpose
This source is a focused Rust UI regression for diagnostic codemap, span, and rendered source location behavior. It targets unicode regression for issue 3, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Compiler-facing constructs include `span rendering`, `diagnostic source snippets`, `unicode/tab handling`.

## Control Flow
The test enters through `main`; then intentionally emits diagnostics so span mapping, labels, tabs, Unicode widths, and multi-file snippets can be compared; then expects 0 error annotation(s) and 1 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for diagnostic codemap, span, and rendered source location behavior. Compiletest directives steer the harness with `check-pass`. Diagnostic integration checks source-map byte positions, rendered spans, labels, and formatting stability.

## Risks
Codemap tests are fragile across span-label formatting, tab width, Unicode width, and multi-span rendering changes.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics. Inline annotations request 0 error(s), 1 warning(s), and 0 note/help marker(s).
