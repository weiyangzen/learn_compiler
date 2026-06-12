# Research: sources/rust-clippy/clippy_lints/src/derive/mod.rs

## Purpose
This module declares the grouped `Derive` late lint pass for trait-derive consistency checks. It owns lint declarations for `DERIVE_ORD_XOR_PARTIAL_ORD`, `DERIVE_PARTIAL_EQ_WITHOUT_EQ`, `DERIVED_HASH_WITH_MANUAL_EQ`, `EXPL_IMPL_CLONE_ON_COPY`, and `UNSAFE_DERIVE_DESERIALIZE`.

## Important APIs/Data Structures
The pass uses `declare_clippy_lint!`, `declare_lint_pass!`, and `LateLintPass::check_item`. It matches `ItemKind::Impl`, `Impl::of_trait`, `self_ty.basic_res()`, `type_of(...).skip_norm_wip()`, and `tcx.is_automatically_derived`.

## Control Flow
For every trait impl, it resolves the implemented trait and self type. If the self type maps to a local ADT, it dispatches to submodules. Hash/manual-eq and ord/partial-ord checks run for both derived and manual impls. Automatically derived impls additionally run unsafe-deserialize and partial-eq-without-eq checks; manual impls run explicit-clone-on-copy.

## Dependencies
It depends on `clippy_utils::res::MaybeResPath`, rustc HIR item/impl types, and child modules under `derive/`.

## Integration Points
The module is a lint registry and router. Submodules perform the actual diagnostics but rely on this file to provide trait refs, type information, ADT HIR IDs, and derived/manual status.

## Risks
Incorrect self-type resolution would suppress all subchecks. The automatic-derived split is central: moving a check across that branch can create false positives on generated impls or miss manual-impl issues.

## Test/Build Signals
Good signals are UI tests for each declared lint, including local vs nonlocal self types, derived vs manual impls, and trait aliases or paths that still resolve to the expected traits.
