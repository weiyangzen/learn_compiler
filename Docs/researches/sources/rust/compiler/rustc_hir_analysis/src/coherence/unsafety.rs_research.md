# Research: sources/rust/compiler/rustc_hir_analysis/src/coherence/unsafety.rs

## Purpose

`unsafety.rs` checks that trait impl declarations use `unsafe` exactly when required by the implemented trait, unsafe field rules for `Copy`, or `#[may_dangle]`-style drop-check attributes.

## Important APIs/Data Structures

- `check_item(tcx, def_id, trait_header, trait_def)` is the only exported helper.
- The function inspects `ImplTraitHeader` for the instantiated trait ref, declared impl safety, and polarity.
- It derives an effective trait safety from `TraitDef::safety`, except `Copy` becomes unsafe to implement for self types with unsafe fields.
- `unsafe_attr` records whether an own generic parameter has `pure_wrt_drop`, reported as `may_dangle`.

## Control Flow

The checker computes the impl trait ref and effective required safety. If a safe trait with no unsafe drop attribute is implemented with `unsafe impl`, positive or reservation impls receive E0199 with a machine-applicable suggestion to remove `unsafe`. If an unsafe trait or unsafe `Copy` requirement is implemented safely, it emits E0200 with a note explaining either unsafe fields or unchecked trait invariants and suggests adding `unsafe`. If a safe trait has `#[may_dangle]` but the impl is not unsafe, it emits E0569. Unsafe negative impls are assumed already reported during AST validation; valid safe/unsafe combinations return success.

## Dependencies

The file depends on impl polarity, HIR `Safety`, lang item detection for `Copy`, trait printing, trait definitions, generic parameter metadata, diagnostics, and spans.

## Integration Points

`coherence/mod.rs` calls `unsafety::check_item` from `coherent_trait` after general impl restrictions and object-overlap checks and before orphan and builtin trait checks complete. Its result is part of the same per-trait coherence query.

## Risks

This file is small but language-facing. Incorrect effective safety for `Copy` with unsafe fields could allow safe impls that should require human-reviewed invariants. Mishandling negative or reservation impl polarity could duplicate AST validation errors or accept malformed unsafe negative impls. Suggestions must preserve spans because they edit the impl header directly.

## Test/Build Signals

Build signals include successful access to `ImplTraitHeader` and trait safety metadata. Test signals should cover unnecessary `unsafe impl` for safe traits, missing `unsafe` for unsafe traits, `Copy` impls for types with unsafe fields, `#[may_dangle]` requiring unsafe impls, negative impl behavior, reservation impl behavior, and suggestion spans for adding or removing `unsafe`.
