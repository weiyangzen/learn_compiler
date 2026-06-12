# Research: sources/rust-clippy/clippy_lints/src/arc_with_non_send_sync.rs

## Purpose
This file implements `ARC_WITH_NON_SEND_SYNC`, warning when `Arc::new` wraps a concrete type that is not both `Send` and `Sync`.

## Important APIs/data structures
The pass is `ArcWithNonSendSync` declared with `declare_lint_pass!`. It uses type walking to reject generic type parameters, `implements_trait` to test `Send` and `Sync`, and `with_forced_trimmed_paths!` for concise notes.

## Control flow
`check_expr` matches calls to `Arc::new(arg)`, confirms the receiver type is the diagnostic `Arc`, rejects expansion/proc-macro cases and generic-containing argument types, evaluates `Send`/`Sync`, builds a reason string, and emits notes/help.

## Dependencies
It depends on HIR call/path forms, rustc type checking, diagnostic items for `Arc`, `Send`, and `Sync`, and Clippy proc-macro detection.

## Integration points
The lint runs as a late pass where type information is available.

## Risks
Generic-containing types are skipped to avoid premature conclusions. Trait implementation checks can be affected by inference and opaque types.

## Test/build signals
UI tests should cover `!Send`, `!Sync`, neither, generic arguments, macro exclusions, and normal `Send + Sync` types.
