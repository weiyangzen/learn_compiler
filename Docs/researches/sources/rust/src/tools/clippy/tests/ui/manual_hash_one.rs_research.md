# Research: sources/rust/src/tools/clippy/tests/ui/manual_hash_one.rs

## Purpose
This fixture tests Clippy recognition of `manual_hash_one` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_hash_one`, `clippy::needless_borrows_for_generic_args`. Functions include `returned`, `unsized_receiver`, `owned_value`, `reused_hasher`, `reused_hasher_in_return`, `no_hash`, `hash_twice`, `other_hasher`, plus 4 more. Types include structs none, enums none, and traits none. Macros defined here: `m`.

## Control Flow
macro invocations and macro-generated spans (1 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::hash::{BuildHasher, Hash, Hasher}`. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
93 source lines; lint attributes mention `clippy::manual_hash_one`, `clippy::needless_borrows_for_generic_args`; no special compiletest directive beyond inline lint attributes.
