# Research: sources/rust/src/tools/clippy/clippy_lints/src/impl_hash_with_borrow_str_and_bytes.rs

## Purpose
This file implements `IMPL_HASH_BORROW_WITH_STR_AND_BYTES`, warning when a type implements `Hash` while also implementing both `Borrow<str>` and `Borrow<[u8]>`, because those borrowed forms cannot satisfy equivalent `Hash` semantics.

## Important APIs/Data Structures
`ImplHashWithBorrowStrBytes` is a `LateLintPass`. `check_item` inspects impl items, identifies `Hash` impls, determines the self type, and uses `implements_trait` for `Borrow<str>` and `Borrow<[u8]>`.

## Control Flow
The checker matches trait impls whose trait path resolves to diagnostic `Hash`. It then looks up diagnostic `Borrow` and verifies both borrow implementations exist for the impl self type. If so, it emits the lint at the `Hash` trait path with explanatory notes and removal-oriented help.

## Dependencies
The implementation depends on diagnostic item lookup for `Hash` and `Borrow`, trait implementation probing, `Ty::new_slice` for `[u8]`, and HIR impl inspection.

## Integration Points
This standalone late lint reports at the `Hash` impl rather than at either `Borrow` impl, because the conflict exists only when all three implementations are present.

## Risks
The lint assumes standard `str` and `[u8]` hash behavior and trait semantics. It may report even if a type's custom `Hash` implementation is intentionally nonstandard, but the point is that `Borrow` contracts require equivalence.

## Test/Build Signals
Tests should cover all three impls, only one `Borrow` impl, no `Hash` impl, generic self types, type aliases, and cases where `Borrow` or `Hash` diagnostic items are unavailable or shadowed.
