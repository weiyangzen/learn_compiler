# Research: sources/rust/tests/ui/diagnostic_namespace/on_unimplemented/on_impl_trait.rs

## Purpose
Exercises `#[diagnostic::on_unimplemented]` customization for trait obligation diagnostics. In-file comments add: ! used to ICE, see <https://github.com/rust-lang/rust/issues/130627> ! Instead it should just ignore the diagnostic attribute

## Important APIs/Data Structures
Primary Rust items: `trait Test`, `trait Alias`, `fn foo`, `fn main`. Important attributes: `#[diagnostic::on_unimplemented(message = "blah", label = "blah", note = "blah")]`, `#[diagnostic::on_unimplemented]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, WARN=1. Representative annotations: WARN: `#[diagnostic::on_unimplemented]` can only be applied to trait definitions; ERROR: the trait bound `{integer}: Alias` is not satisfied.
