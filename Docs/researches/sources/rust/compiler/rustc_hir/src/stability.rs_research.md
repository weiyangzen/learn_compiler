# Research: sources/rust/compiler/rustc_hir/src/stability.rs

## Purpose
Defines HIR-level representations for stability attributes: regular stability, const stability, partial const stability, default body stability, stable version markers, and unstable reasons.

## Important APIs/Data Structures
- `VERSION_PLACEHOLDER` marks recently stabilized features before release substitution.
- `Stability { level, feature }` represents `#[stable]` and `#[unstable]`.
- `ConstStability` and `PartialConstStability` represent `#[rustc_const_stable]` and `#[rustc_const_unstable]`, with promotable and indirect-stability flags.
- `StabilityLevel::{Unstable,Stable}` stores reason, issue, implied feature names, old names, stable version, and unstable-module allowances.
- `StableSince::{Version,Current,Err}` records parsed stabilization versions or parse errors.
- `UnstableReason::{None,Default,Some}` supports optional diagnostic reasons.

## Control Flow
Methods are simple classifiers and constructors. `ConstStability::from_partial` adds the indirect flag to a partial value. `ConstStability::unmarked` mirrors regular stability for forced-unstable behavior. `stable_since` returns version data only for stable levels. `UnstableReason` converts between enum and optional `Symbol`.

## Dependencies
Depends on `rustc_span::{Symbol,sym,ErrorGuaranteed}`, `RustcVersion` re-exported by the crate root, and derive macros for encoding, decoding, printing attributes, and stable hashing.

## Integration Points
Used by stability checking and metadata encoding to decide whether items, const contexts, and default trait bodies are usable on a given channel. Diagnostics consume `feature`, `issue`, and reason data.

## Risks
The placeholder constant is intentionally written with `concat!` to avoid replacement tooling; changing that form would affect release automation. `StableSince::Err` carries an `ErrorGuaranteed`, so consumers must tolerate already-emitted errors. Const stability has split full/partial forms, making it easy to accidentally lose `const_stable_indirect`.

## Test/Build Signals
No direct tests. Stability UI tests and metadata roundtrips are the primary signals.
