# Research: sources/rust/src/tools/clippy/clippy_lints/src/arc_with_non_send_sync.rs

## Purpose
This file implements `ARC_WITH_NON_SEND_SYNC`, warning when `Arc::new` wraps a type that is not both `Send` and `Sync`.

## Important APIs/Data Structures
The pass is declared with `declare_lint_pass!(ArcWithNonSendSync => [ARC_WITH_NON_SEND_SYNC])`. It uses trait checks for `Send` and `Sync`, type walking to avoid generic parameters, and `with_forced_trimmed_paths` for readable diagnostics.

## Control Flow
`check_expr` identifies calls of the form `Arc::new(arg)`, rejects macro/proc-macro expansions and generic-containing argument types, resolves the `Send` and `Sync` traits, and tests the argument type against both. If either trait is missing, it emits notes explaining why `Arc<T>` is unsuitable and suggests `Rc`, `Mutex`, or making the type thread-safe.

## Dependencies
It depends on `clippy_utils` diagnostics, proc-macro filtering, `MaybeDef`, `implements_trait`, rustc HIR call/path APIs, rustc type APIs, and diagnostic symbols.

## Integration Points
This late lint pass integrates with type checking and rustc diagnostic items for `Arc`, `Send`, and `Sync`.

## Risks
The lint intentionally avoids generic argument types, so some cases are false negatives. It focuses on direct `Arc::new` calls, not all ways to construct an `Arc`. Trait resolution changes can affect results.

## Test/Build Signals
Tests should cover non-`Send`, non-`Sync`, neither, generic types, proc-macro expansions, and valid thread-safe types. Build validates diagnostic item names and trait APIs.
