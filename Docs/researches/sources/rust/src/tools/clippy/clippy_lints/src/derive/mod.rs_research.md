# Research: sources/rust/src/tools/clippy/clippy_lints/src/derive/mod.rs

## Purpose
This module declares and dispatches derive-related consistency lints: `DERIVE_ORD_XOR_PARTIAL_ORD`, `DERIVE_PARTIAL_EQ_WITHOUT_EQ`, `DERIVED_HASH_WITH_MANUAL_EQ`, `EXPL_IMPL_CLONE_ON_COPY`, and `UNSAFE_DERIVE_DESERIALIZE`.

## Important APIs/Data Structures
`Derive` is a `LateLintPass` declared with `declare_lint_pass!`. The module also owns submodules for each lint's implementation and exposes lint metadata through `declare_clippy_lint!`.

## Control Flow
`check_item` filters for trait impl items whose self type resolves to a local ADT. It obtains the trait reference, self type, ADT HIR ID, and automatic-derive flag. It always runs the hash/manual-eq and ord/partial-ord checks, then routes derived impls to `unsafe_derive_deserialize` and `derive_partial_eq_without_eq`, while routing manual impls to `expl_impl_clone_on_copy`.

## Dependencies
The dispatcher depends on HIR impl matching, trait resolution, type-of queries for impl owners, automatic-derived metadata, `MaybeResPath`, and the helper modules in this directory.

## Integration Points
This is the single pass registered for all derive consistency lints. Individual helper files keep lint-specific logic isolated while sharing trait-impl traversal and ADT filtering here.

## Risks
The dispatcher only handles impl items for local ADTs, so behavior depends on how derives and proc macros are represented in HIR. Incorrect automatic-derived classification would send an impl to the wrong helper path.

## Test/Build Signals
Tests should exercise every declared lint through this shared pass and include manual impls, derive-generated impls, non-local/self types that should be ignored, and lint allow placement on the target ADT.
