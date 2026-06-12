# Research: sources/rust-clippy/clippy_lints/src/impl_hash_with_borrow_str_and_bytes.rs

## Purpose

`impl_hash_with_borrow_str_and_bytes.rs` warns when a type implements `Hash`, `Borrow<str>`, and `Borrow<[u8]>`, because the `Borrow`/`Hash` equivalence contract cannot be satisfied for both string and byte-slice views.

## Important APIs/Data Structures

The pass is `ImplHashWithBorrowStrBytes`. It inspects `impl` items for the diagnostic `Hash` trait and then uses `implements_trait` to check the same self type against `Borrow<str>` and `Borrow<[u8]>`.

## Control Flow

`check_item` matches trait impls, obtains the implemented type, verifies the impl target is `Hash`, locates the `Borrow` trait, and tests the two borrowed forms. If both are present, it emits a correctness diagnostic with notes explaining the semantic mismatch and suggestions to remove a borrow impl or avoid `Hash`.

## Dependencies

Dependencies include HIR item/impl nodes, rustc `Res` and `DefKind`, diagnostic symbols for `Hash` and `Borrow`, type construction for `[u8]`, and Clippy trait-implementation utilities.

## Integration Points

The lint integrates with Clippy correctness checks around trait contracts and emits at the `Hash` impl because that is where all three problematic traits meet.

## Risks

Risk is low for the targeted semantic issue, but the lint only fires while visiting the `Hash` impl and depends on trait resolution seeing the two `Borrow` impls. Conditional/generic impls may require careful solver behavior.

## Test/Build Signals

Tests should cover direct impls for owned string wrappers, missing one of the three traits, generic types, aliases if applicable, separate modules/order of impls, and diagnostic notes.
