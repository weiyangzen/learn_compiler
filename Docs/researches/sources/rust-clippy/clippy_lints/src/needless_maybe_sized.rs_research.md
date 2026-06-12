# Research: sources/rust-clippy/clippy_lints/src/needless_maybe_sized.rs

## Purpose
Finds `?Sized` bounds on type parameters that are made ineffective by another positive bound whose supertrait chain requires `Sized`.

## Important APIs/Data Structures
`Bound` stores the bounded parameter `DefId`, identifier, trait bound, and positions needed for bound removal. `type_param_bounds` iterates HIR generic predicates. `path_to_sized_bound` recursively walks explicit super predicates and returns the trait path leading to `Sized`.

## Control Flow
`check_generics` first collects maybe-`Sized` bounds keyed by type parameter. It then scans ordinary trait bounds for the same parameter, follows supertraits to `Sized`, skips proc-macro-originated bounds, emits a note explaining the causality chain, and suggests removing the `?Sized` bound span.

## Dependencies
Uses HIR generics and where predicates, rustc trait predicate metadata, `DefIdMap`, lang item lookup for `Sized`, and Clippy proc-macro filtering.

## Integration Points
Runs late on every generics node, so it covers functions, impls, traits, type aliases, and other generic item forms that expose `Generics`.

## Risks
The lint returns after the first finding per generics block. It only follows explicit positive super predicates and intentionally avoids macro-generated code.

## Test/Build Signals
UI coverage should include direct `T: Sized + ?Sized`, indirect supertraits, where clauses, multiple parameters, proc macros, negative/non-trait bounds, and removal spans.
