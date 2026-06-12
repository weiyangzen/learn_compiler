# Research: sources/rust/compiler/rustc_pattern_analysis/src/lib.rs

## Purpose

This is the crate root for `rustc_pattern_analysis`. It exposes the generic pattern-analysis modules, gates rustc-specific integration behind the `rustc` feature, and defines the `PatCx` abstraction that lets the same usefulness algorithm run both inside rustc and in standalone tests or consumers.

## Important APIs/Data Structures

- Public modules: `constructor`, `pat`, `pat_column`, and `usefulness`.
- Feature-gated modules: `errors`, `lints`, and `rustc`.
- `PrivateUninhabitedField` marks fields whose private uninhabitedness should be skipped during analysis.
- `PatCx` is the core context trait. It supplies pattern type, error, variant index, string literal, arm data, pattern data, constructor arity, constructor field types, constructor sets, variant debug printing, bug reporting, complexity handling, optional range lints, deref-pattern checks, and feature switches.
- `MatchArm` wraps a lowered pattern with guard state and arm metadata.
- `rustc_index::{Idx, IndexVec}` is re-exported to avoid version mismatches for downstream users.

## Control Flow

The crate root does not run analysis itself. Consumers implement `PatCx`, lower patterns into `DeconstructedPat`, wrap them as `MatchArm`, and call `usefulness::compute_match_usefulness`. The `rustc` feature adds `rustc::analyze_match`, which supplies rustc-specific `PatCx` behavior.

## Dependencies

This file depends directly on `std::fmt`, `rustc_index`, `constructor::{Constructor, ConstructorSet, IntRange}`, and `pat::DeconstructedPat`. Its trait definitions are depended on by all major modules in the crate.

## Integration Points

`constructor.rs` calls `PatCx` for arity, field types, constructor sets, and bugs. `usefulness.rs` calls it for complexity limits, range lints, deref pattern validation, and empty-type policy. `rustc.rs` implements it for rustc THIR/types; `tests/common/mod.rs` implements it for toy test types.

## Risks

`PatCx` implementors must preserve constructor invariants: arity and field-type iterators must match, `ctors_for_ty` must respect `ConstructorSet` semantics, and `report_mixed_deref_pat_ctors` must produce an aborting error. Incorrect `PrivateUninhabitedField` marking can expose private emptiness. Defaults such as `exhaustive_witnesses = false` are performance-sensitive.

## Test/Build Signals

Compile checks ensure implementors satisfy the trait. The standalone tests exercise a toy `PatCx`; rustc builds exercise the `RustcPatCtxt` implementation. Changes here usually require checking both feature configurations because `errors`, `lints`, and `rustc` are feature-gated.
