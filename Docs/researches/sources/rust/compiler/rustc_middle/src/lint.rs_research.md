# Research: sources/rust/compiler/rustc_middle/src/lint.rs

## Purpose
This file defines lint level metadata, lint expectation records, shallow lint-level lookup, final lint-level adjustment, and the central low-level lint emission helper used by rustc diagnostics.

## Important APIs/Data Structures
`LintLevelSource` records whether a level came from defaults, attributes, or the command line. `LevelSpec<Id>` couples a `Level`, optional expectation id, and source while enforcing valid combinations in `new`. `UnstableLevelSpec` and `StableLevelSpec` specialize expectation id types. `ShallowLintLevelMap` stores per-owner lint specs in a `SortedMap<ItemLocalId, FxIndexMap<LintId, StableLevelSpec>>` plus recorded expectations. `LintExpectation` stores expectation metadata such as reason, span, whether it targets `unfulfilled_lint_expectations`, and lint tool. `emit_lint_base` is the core diagnostic-emission entry point for `Diagnostic` implementors.

## Control Flow
`reveal_actual_level_spec` starts with an explicit or default lint level, applies the `warnings` group when relevant, caps levels using `--cap-lints`, and applies driver caps. `ShallowLintLevelMap::probe_for_lint_level_spec` checks the current HIR id, then walks parents, switching owner maps when traversal crosses owner boundaries. `emit_lint_base` converts lint levels to diagnostic levels, suppresses allowed lints unless future-incompatibility requires tracking, disables suggestions for external macro spans, builds or skips diagnostics according to warning emission state, attaches lint ids and future-incompat notes, explains level sources, and emits.

## Dependencies
The file depends on `rustc_session::lint` for lint definitions and levels, `rustc_errors` for diagnostics, `rustc_hir` for HIR ids, `rustc_span` for spans and symbols, and `TyCtxt` for HIR parent traversal and owner-specific shallow maps.

## Integration Points
`TyCtxt::lint_level_spec_at_node` exposes effective lint lookup. Lint passes and contexts should use higher-level wrappers that ultimately call `emit_lint_base`. Future-incompatibility reporting integrates with session options and lint metadata. Expectation ids integrate with late expectation checking outside this file.

## Risks
`LevelSpec::new` panics on invalid level/expectation combinations, so callers must respect the level contract. External macro suppression is subtle because future-incompat lints and `find_attr` internal linting bypass some suppression. The source snapshot contains a duplicated `pub reason: Option<Symbol>,` field in `LintExpectation`, which is a compile-time risk if present in the checked source.

## Test/Build Signals
Compilation validates the private `LevelSpec` invariants and struct fields. UI lint tests should cover `warnings`, caps, `force-warn`, expectations, external macros, future-incompat diagnostics, lint reasons, and command-line implication notes. The duplicated `reason` field would be caught immediately by `cargo check` or rustc bootstrap builds.
