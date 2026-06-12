# Research: sources/rust/tests/rustdoc-js/auxiliary/interner.rs

## Purpose
Rust source fixture for rustdoc search behavior in `interner.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `CanonicalVarKind`, struct `TyKind`, struct `TypeFlags`, struct `UniverseIndex`, struct `BoundVar`, struct `ConstKind`, struct `DebruijnIndex`, struct `RegionKind`, struct `WithInfcx`, struct `TyVid`, struct `ConstVid`, trait `Interner`, trait `DebugWithInfcx`, trait `TypeVisitable`, and additional declarations. Implementation blocks exercise `impl VisitorResult for ()`. Feature gates expose unstable syntax needed by this fixture: `associated_type_defaults`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
source-level imports/reexports: use std::cmp::Ord; use std::fmt::{Debug, Formatter}; use std::hash::Hash; use std::ops::ControlFlow; unstable feature gates: associated_type_defaults.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data. Acts as an auxiliary crate dependency for another listed rustdoc test rather than a standalone top-level assertion file.

## Risks
Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 228 lines with 0 rustdoc directives. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
