# Research: sources/rust/tests/ui/codemap_tests/two_files_data.rs

## Purpose
This source is a focused Rust UI regression for diagnostic codemap, span, and rendered source location behavior. It targets two files data, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Types/traits: `Foo`, `Bar`. Compiler-facing constructs include `span rendering`, `diagnostic source snippets`, `multi-file diagnostics`.

## Control Flow
The test enters through crate-level parsing/type checking; then intentionally emits diagnostics so span mapping, labels, tabs, Unicode widths, and multi-file snippets can be compared; then relies on the UI harness to compare the observed compiler output with checked-in expectations.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for diagnostic codemap, span, and rendered source location behavior. Compiletest directives steer the harness with `ignore-auxiliary (used by `./two_files.rs`)`. Diagnostic integration checks source-map byte positions, rendered spans, labels, and formatting stability.

## Risks
Codemap tests are fragile across span-label formatting, tab width, Unicode width, and multi-span rendering changes.

## Test/Build Signals
The expected signal is stable compiletest output for this UI fixture, including success or diagnostics captured by the harness.
