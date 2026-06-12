# Research: sources/rust/tests/ui/diagnostic_namespace/on_unmatch_args/notes_on_extra_args.rs

## Purpose
Exercises `#[diagnostic::on_unmatch_args]` customization for macro argument mismatch diagnostics.

## Important APIs/Data Structures
Primary Rust items: `macro_rules! pair`, `fn main`. Important attributes: `#[diagnostic::on_unmatch_args( message = "{This}! expects exactly two arguments", label = "unexpected extra input starts here", note = "this macro expects a type and a value, like `pair!(u8, 0)`", note = "make sure to pass both arguments", )]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `match` arms drive pattern or type-checking coverage; looping constructs exercise parser or control-flow diagnostics; macros or procedural macros are part of the diagnostic surface; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, NOTE=5. Representative annotations: NOTE: when calling this macro; NOTE: while trying to match meta-variable `$value:expr`; ERROR: pair! expects exactly two arguments; NOTE: unexpected extra input starts here.
