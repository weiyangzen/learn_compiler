# Research: sources/rust/src/tools/rust-analyzer/crates/cfg/src/dnf.rs

## Purpose
This file lowers `CfgExpr` predicates into disjunctive normal form so rust-analyzer can explain why code is inactive and suggest cfg changes that would activate it.

## Important APIs/Data Structures
`DnfExpr` contains `conjunctions: Vec<Conjunction>`. Internal structures are `Conjunction` with `literals: Vec<Literal>` and `Literal` with `negate` plus optional `CfgAtom`. Public methods are `DnfExpr::new`, `why_inactive`, and `compute_enable_hints`. Helpers include `make_nnf`, `make_nnf_neg`, `make_dnf`, `distribute_conj`, and `flatten`.

## Control Flow
Construction first converts to negation normal form, pushing `not` inward with DeMorgan rules and removing double negations. It then distributes conjunctions over disjunctions and flattens nested `all`/`any` nodes. `why_inactive` walks each conjunction, collecting enabled atoms that should be disabled and disabled atoms that should be enabled. `compute_enable_hints` creates `CfgDiff`s that would make individual conjunctions true.

## Dependencies
The file depends on `CfgAtom`, `CfgDiff`, `CfgExpr`, `CfgOptions`, `InactiveReason`, `rustc_hash::FxHashSet`, and formatting traits.

## Integration Points
`cfg/src/lib.rs` re-exports `DnfExpr`. Diagnostics and assists can call `why_inactive` and `compute_enable_hints` to explain inactive code and propose cfg toggles.

## Risks
The header notes the algorithm is messy and inefficient. DNF distribution can grow combinatorially for expressions with many nested disjunctions. Invalid expressions are represented with `None` atoms and cause explanation/hint computation to return `None` for those paths.

## Test/Build Signals
`tests.rs` covers smoke cases, distribution, DeMorgan conversion, flattening, regressions, inactive reasons, enable hints, impossible hints, and 512 randomized arbitrary expressions.
