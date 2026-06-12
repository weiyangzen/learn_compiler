# Research: sources/rust/tests/ui/codemap_tests/two_files.rs

## Purpose
This source is a focused Rust UI regression for diagnostic codemap, span, and rendered source location behavior. It targets two files, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `Baz`. Impl blocks cover `Bar for Baz`. Compiler-facing constructs include `span rendering`, `diagnostic source snippets`, `multi-file diagnostics`.

## Control Flow
The test enters through `main`; then intentionally emits diagnostics so span mapping, labels, tabs, Unicode widths, and multi-file snippets can be compared; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for diagnostic codemap, span, and rendered source location behavior. Diagnostic integration checks source-map byte positions, rendered spans, labels, and formatting stability.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Codemap tests are fragile across span-label formatting, tab width, Unicode width, and multi-span rendering changes.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
