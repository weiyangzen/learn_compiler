# Research: sources/rust/src/tools/clippy/clippy_lints/src/unconditional_recursion.rs

## Purpose
This lint detects unconditional recursion patterns that rustc's general recursion lint may miss, especially in trait implementations such as `PartialEq`, `ToString`, `From`, and `Default`/`new` delegation loops.

## Important APIs/Data Structures
The pass is `UnconditionalRecursion`, which stores `default_impl_for_type: FxHashMap<DefId, DefId>` mapping types with custom `Default` impls to return-call targets. Key helpers include `check_partial_eq`, `check_to_string`, `check_from`, `check_default_new`, `matches_ty`, and the `CheckCalls` visitor.

## Control Flow
`check_fn` only considers methods whose effective return expression is unconditional. It dispatches by method name: `eq`/`ne` detect self-recursive comparisons, `to_string` detects recursive trait method calls, `from` detects calls through blanket `Into::into`, and `check_default_new` detects static constructors that call `Default::default` when the default impl delegates back.

## Dependencies
It depends heavily on rustc type checking, HIR parent traversal, trait diagnostic items, associated item metadata, `ReturnsVisitor`, `fn_def_id_with_node_args`, and `lower_ty`.

## Integration Points
This standalone `LateLintPass` declares `UNCONDITIONAL_RECURSION`. It complements rustc's own recursion lint by targeting trait blanket-impl and operator desugaring cases.

## Risks
The lint is intentionally pattern-specific; it can miss recursion hidden behind wrappers or control flow. Incorrect trait/receiver type matching could create false positives, so the code uses exact trait IDs and type matching for blanket reference impls.

## Test/Build Signals
Tests should cover `PartialEq::eq/ne` via operators and methods, `ToString::to_string`, `From::from` calling `into`, default/new delegation loops, conditional returns that should suppress linting, derived impl exclusions, and trait impl parent detection. Build risk is high around rustc HIR/typeck/trait APIs.
