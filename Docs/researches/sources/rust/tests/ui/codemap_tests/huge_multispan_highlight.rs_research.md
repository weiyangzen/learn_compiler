# Research: sources/rust/tests/ui/codemap_tests/huge_multispan_highlight.rs

## Purpose
This source is a focused Rust UI regression for diagnostic codemap, span, and rendered source location behavior. It targets huge multispan highlight, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Compiler-facing constructs include `span rendering`, `diagnostic source snippets`.

## Control Flow
The test enters through `main`; then intentionally emits diagnostics so span mapping, labels, tabs, Unicode widths, and multi-file snippets can be compared; then relies on the UI harness to compare the observed compiler output with checked-in expectations.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for diagnostic codemap, span, and rendered source location behavior. Compiletest directives steer the harness with `revisions: ascii unicode`, `compile-flags: --color=always`, `[ascii] compile-flags: --error-format=human`, `[unicode] compile-flags: -Zunstable-options --error-format=human-unicode`, `ignore-windows`. Diagnostic integration checks source-map byte positions, rendered spans, labels, and formatting stability.

## Risks
Codemap tests are fragile across span-label formatting, tab width, Unicode width, and multi-span rendering changes.

## Test/Build Signals
Compile flags from directives are `compile-flags: --color=always`, `[ascii] compile-flags: --error-format=human`, `[unicode] compile-flags: -Zunstable-options --error-format=human-unicode`.
