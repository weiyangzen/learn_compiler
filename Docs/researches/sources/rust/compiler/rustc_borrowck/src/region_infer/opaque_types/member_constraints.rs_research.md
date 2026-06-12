# Research: sources/rust/compiler/rustc_borrowck/src/region_infer/opaque_types/member_constraints.rs

## Purpose

`member_constraints.rs` applies opaque-type member-region constraints while computing definition-site hidden types. It determines when a region appearing in a hidden type must be equal to one of the opaque type's captured lifetime arguments, then mutates a temporary region-value context to choose a valid argument region.

## Important APIs and Data Structures

- `apply_member_constraints()` is the module entry point used by opaque-type inference.
- `apply_member_constraint()` chooses a minimum viable captured argument region for a member SCC.
- `CollectMemberConstraintsVisitor` scans defining hidden types and records which SCCs contain member regions.
- The collected map is `FxHashMap<ConstraintSccIndex, Vec<&DefiningUse<'tcx>>>`.
- It relies on `RegionCtxt`, `DefiningUse`, `ConstraintSccIndex`, `RegionVid`, `GenericArgsRef`, and type visitor traits.

## Control Flow

The module first visits every defining use's hidden type and records each free `ReVar` region SCC as needing the defining use's argument regions. It skips bound regions, skips non-free-region types early, handles closure/coroutine args by visiting only child generics, and ignores bivariant alias args that are not captured.

After collection, it walks SCCs from smallest to larger outlivers in the constraint graph. For each SCC it first propagates existing successor region values into the temporary `scc_values`, matching the lower-bound behavior of normal region solving. Then each registered member constraint is applied.

`apply_member_constraint` bails out if the member reaches a non-root placeholder universe. It filters candidate argument regions by lower bounds already present in the member value and upper bounds discovered through the reverse SCC graph. Among remaining choices it selects a deterministic minimum from the totally ordered comparable subset and adds that choice's SCC value into the member SCC.

## Dependencies

This file depends on the opaque-type `DefiningUse`, the slim `RegionCtxt`, universal-region relations, reverse SCC upper-bound traversal, type flags, alias variances, closure/coroutine generic layout, and tracing instrumentation.

## Integration Points

`compute_definition_site_hidden_types` in `opaque_types/mod.rs` calls `apply_member_constraints` after collecting defining uses and before folding hidden types back to opaque definition parameters. Its updates are intentionally local to the temporary `RegionCtxt`; final borrowck constraints are still enforced later by equating each opaque use with the inferred definition-site hidden type.

## Risks

The candidate filter is subtle: lower bounds reject choices smaller than the member, upper bounds reject choices not outlived by all free upper bounds, and incomparable choices are ignored to avoid nondeterminism. Bailing out for higher universes is conservative and may defer to later errors. Mutating temporary SCC values without recomputing SCCs means distinct SCCs can become semantically equal, so downstream code must use equality checks rather than assuming graph SCC identity captures all equality.

## Test and Build Signals

Signals include passing type-alias-impl-trait and return-position-impl-trait tests with captured lifetimes, closure/coroutine hidden types, bivariant alias arguments, higher-ranked placeholders, and repeated defining uses. Regression tests should cover deterministic lifetime selection and errors for hidden regions not equal to captured arguments.
