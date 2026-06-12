# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/target_feature.rs

## Purpose
This file computes enabled `#[target_feature]` sets for functions, including implied features needed for unsafe-call checks and target-feature reasoning.

## Important APIs/Data Structures
- `TargetFeatures<'db>` stores enabled feature symbols in a borrowed-or-owned `Cow<FxHashSet<Symbol>>`.
- `TargetFeatures::from_fn` reads direct attributes and expands implications.
- `TargetFeatures::from_fn_no_implications` reads only direct attributes.
- `TARGET_FEATURE_IMPLICATIONS` lazily builds a map from feature symbols to implied feature symbols.

## Control Flow
`from_fn` calls the no-implication path, then performs a queue-based transitive closure over the static implication table. The lazy map merges duplicate feature names that appear for multiple architectures.

## Dependencies
It depends on HIR function ids, attribute flags, interned `Symbol`, `FxHashMap`, `FxHashSet`, and `LazyLock`.

## Integration Points
The result feeds unsafe checking and any function-level target-feature compatibility logic. Attribute parsing is delegated to `AttrFlags::target_features`.

## Risks
The implication table is manually copied rather than sourced from rustc, so it can drift from compiler behavior. Architecture-specific duplicate features are merged globally, which may over-approximate implications for a specific target. New target features require manual table maintenance.

## Test/Build Signals
There are no local tests in this file. Target-feature unsafe-check tests and build failures from symbol/attribute API changes are the likely signals.
