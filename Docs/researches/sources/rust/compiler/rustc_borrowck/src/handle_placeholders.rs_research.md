# Research: sources/rust/compiler/rustc_borrowck/src/handle_placeholders.rs

## Purpose

`handle_placeholders.rs` lowers higher-kinded outlives constraints involving placeholders and universes into ordinary region outlives constraints before region inference proceeds. It annotates constraint SCCs with universe and placeholder reachability facts, detects SCCs that reach placeholders they cannot name, and adds conservative constraints to `'static` as a temporary approximation.

## Important APIs and Data Structures

- `LoweredConstraints` packages the rewritten constraint graph, frozen region definitions, SCC annotations, outlives constraints, type tests, liveness constraints, universe causes, and placeholder indices.
- `SccAnnotations` implements `scc::Annotations<RegionVid>` and stores per-SCC `RegionTracker` annotations.
- `PlaceholderReachability` tracks the highest-universe reachable placeholder plus min/max placeholder ids.
- `RegionTracker` is the SCC annotation. It tracks reachable placeholders, the maximum universe nameable from the SCC, and the representative region.
- `region_definitions` creates `RegionDefinition` entries from inference variable info, records whether placeholders exist, and installs external names from universal regions.
- `compute_sccs_applying_placeholder_outlives_constraints` is the main lowering entry point.
- `rewrite_placeholder_outlives` adds one `representative: 'static` constraint per problematic SCC.

## Control Flow

`compute_sccs_applying_placeholder_outlives_constraints` first builds region definitions and destructures the type-checker region constraints. It computes SCCs over the outlives graph with `RegionTracker` annotations. If there are no placeholders, it returns the original constraints with computed SCC metadata.

When placeholders are present, it calls `rewrite_placeholder_outlives`. That function scans all SCCs except `'static`, asks each annotation for an unnameable reachable placeholder, chooses a `blame_to` region for diagnostics, and pushes an internal `ConstraintCategory::OutlivesUnnameablePlaceholder` edge from the SCC representative to `fr_static`. If any edges were added, SCCs and annotations are recomputed over the expanded constraint set; otherwise the original SCCs are reused.

`RegionTracker` updates merge SCC representatives, propagate the smallest reachable nameable universe, and merge placeholder reachability. `can_name_all_placeholders` and `unnameable_placeholder` encode the universe-nameability tests used elsewhere in region inference and diagnostics.

## Dependencies

The file depends on region inference definitions (`RegionDefinition`, `Representative`, `TypeTest`, `ConstraintSccs`), MIR type-checking constraints (`MirTypeckRegionConstraints`, `Locations`), outlives constraint sets, liveness values, placeholder indices, `UniversalRegionRelations`, `UniverseInfo`, `BorrowckInferCtxt`, `NllRegionVariableOrigin`, SCC graph utilities, and `ConstraintCategory`.

## Integration Points

This runs after MIR type checking has produced region constraints and before the final region inference context consumes lowered constraints. The resulting `LoweredConstraints` feeds region inference, diagnostics, liveness propagation, type tests, and placeholder error reporting. Added constraints are marked as internal `OutlivesUnnameablePlaceholder` so later blame/error paths can recognize placeholder-lowering failures.

## Risks

The algorithm intentionally over-approximates by forcing problematic SCC representatives to outlive `'static`; this can produce conservative errors until higher-kinded reasoning moves fully into the trait solver. SCC annotations must correctly propagate both representative and universe reachability or the code can miss required constraints or add spurious ones. Recomputing SCCs after added edges is necessary; incremental shortcuts would need care because edges to `'static` can merge components. Diagnostic blame uses `DUMMY_SP`, so downstream reporting must recover useful context from constraint categories and universe info.

## Test and Build Signals

Signals include tests with placeholder regions from higher-ranked bounds, legal and illegal universe nameability, SCCs with and without placeholders, constraints that already reach `'static`, and diagnostics for `OutlivesUnnameablePlaceholder`. Build signals include successful construction of `LoweredConstraints`, stable SCC annotation APIs, and preserved behavior when `has_placeholders` is false.
