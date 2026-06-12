# Research: sources/rust/tests/ui/diagnostic_namespace/on_unimplemented/custom-on-unimplemented-diagnostic.rs

## Purpose
Exercises `#[diagnostic::on_unimplemented]` customization for trait obligation diagnostics.

## Important APIs/Data Structures
Primary Rust items: `trait ProviderLt`, `trait ProviderExt`, `struct B`, `fn main`, `impl ProviderExt for T`. Important attributes: `#[diagnostic::on_unimplemented(message = "my message", label = "my label", note = "my note")]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: reference: attributes.diagnostic.on_unimplemented.intro; reference: attributes.diagnostic.on_unimplemented.keys; dont-require-annotations: NOTE.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, NOTE=2. Representative annotations: ERROR: my message [E0599]; NOTE: my label; NOTE: my note.
