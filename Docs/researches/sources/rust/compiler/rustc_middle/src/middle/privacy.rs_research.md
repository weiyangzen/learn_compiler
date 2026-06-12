# Research: sources/rust/compiler/rustc_middle/src/middle/privacy.rs

## Purpose
This file models effective visibility of items at multiple levels and provides update/checking logic used by privacy and reachability analysis.

## Important APIs/Data Structures
`Level` orders visibility levels from `Direct` through `Reexported`, `Reachable`, and `ReachableThroughImplTrait`. `EffectiveVisibility` stores a `Visibility` for each level and provides `at_level`, `public_at_level`, `is_public_at_level`, `from_vis`, and `min`. `EffectiveVisibilities<Id>` wraps an `FxIndexMap<Id, EffectiveVisibility>` and offers public/reachable/exported queries plus update methods.

## Control Flow
`update_root` marks the crate root public. `update_eff_vis` merges a full effective-visibility value into an entry by increasing per-level visibilities. `check_invariants` runs only in debug builds and validates monotonicity from private to direct to reachable-through-impl-trait, plus nominal visibility limits except for implementations and glob-import ambiguity. Generic `update` computes new effective visibility inherited from a parent, optionally capped by `max_vis`, and only increases existing visibility.

## Dependencies
The file depends on HIR item kinds, def kinds, local def ids, visibility comparisons from `crate::ty::Visibility`, stable hashing utilities, and `span_bug!` for invariant failures.

## Integration Points
Privacy checking, exported-item discovery, reachability, dead-code analysis, and rustdoc-like visibility consumers rely on these maps. The levels encode distinctions between direct public access, reexports, interface reachability, and RPIT leakage.

## Risks
Visibility partial ordering can be unordered, and the code has FIXME notes around those cases. Incorrect update levels can make private items reachable or hide public API. Debug-only invariant checks mean release builds rely on analysis correctness. Glob import ambiguity is a special case that must be preserved.

## Test/Build Signals
Privacy UI tests for reexports, glob imports, RPIT leakage, public interfaces, private fields, implementations, and associated items validate behavior. Debug builds exercise `check_invariants`; stable hashing validates query storage.
