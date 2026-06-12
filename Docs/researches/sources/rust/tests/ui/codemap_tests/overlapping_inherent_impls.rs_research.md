# Research: sources/rust/tests/ui/codemap_tests/overlapping_inherent_impls.rs

## Purpose
This source is a focused Rust UI regression for diagnostic codemap, span, and rendered source location behavior. It targets overlapping inherent impls, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `id`, `bar`, `baz`, `main`. Types/traits: `Foo`, `Bar`, `Baz`. Impl blocks cover `Foo`, `Bar<T>`, `Bar<u32>`, `Baz<T>`, `Baz<Vec<T>>`. Compiler-facing constructs include `span rendering`, `diagnostic source snippets`.

## Control Flow
The test enters through `main`; then intentionally emits diagnostics so span mapping, labels, tabs, Unicode widths, and multi-file snippets can be compared; then expects 3 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for diagnostic codemap, span, and rendered source location behavior. Diagnostic integration checks source-map byte positions, rendered spans, labels, and formatting stability.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Codemap tests are fragile across span-label formatting, tab width, Unicode width, and multi-span rendering changes.

## Test/Build Signals
Inline annotations request 3 error(s), 0 warning(s), and 0 note/help marker(s).
