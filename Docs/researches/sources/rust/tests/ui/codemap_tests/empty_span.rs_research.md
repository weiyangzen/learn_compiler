# Research: sources/rust/tests/ui/codemap_tests/empty_span.rs

## Purpose
This source is a focused Rust UI regression for diagnostic codemap, span, and rendered source location behavior. It targets empty span, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `Foo`. Constants/statics: `Foo`. Impl blocks cover `!Sync for Foo`, `Send for &'static Foo`. Compiler-facing constructs include `span rendering`, `diagnostic source snippets`. Enabled unstable features: `negative_impls`.

## Control Flow
The test enters through `main`; then intentionally emits diagnostics so span mapping, labels, tabs, Unicode widths, and multi-file snippets can be compared; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `negative_impls`. Unsafe-sensitive code appears 1 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for diagnostic codemap, span, and rendered source location behavior. Diagnostic integration checks source-map byte positions, rendered spans, labels, and formatting stability.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Codemap tests are fragile across span-label formatting, tab width, Unicode width, and multi-span rendering changes.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
