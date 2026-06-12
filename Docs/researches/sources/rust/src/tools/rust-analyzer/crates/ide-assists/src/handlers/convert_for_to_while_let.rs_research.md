# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_for_to_while_let.rs

## Purpose
This handler converts a Rust `for` loop into an explicit iterator variable plus `while let Some(pat) = iter.next()` loop.

## Important APIs/Data Structures
- `convert_for_loop_to_while_let(acc, ctx)` is the assist handler.
- `is_ref_and_impls_iter_method` detects `&collection` or `&mut collection` forms whose underlying type has `iter` or `iter_mut` returning an iterator.
- `impls_core_iter` checks whether the iterable expression already implements `core::iter::Iterator`.
- It uses `suggest_name::NameGenerator` to avoid colliding with local names when choosing the temporary `iter` variable.

## Control Flow
The assist finds a `ForExpr`, extracts iterable, pattern, and body, and rejects cursor positions inside the loop body. During editing it decides how to obtain an iterator: use the expression directly if it already implements `Iterator`, call `iter`/`iter_mut` for suitable references, parenthesize reference expressions before `.into_iter()` when needed, or call `.into_iter()` by default. It inserts `let mut iter = ...;` before the loop, preserves labels and attributes, constructs `while let Some(pat) = iter.next() { body }`, and replaces the original `for`.

## Dependencies
The file depends on HIR semantic type queries, `FamousDefs` for `core::iter::Iterator`, method-candidate iteration, name suggestion helpers, AST factories, syntax editor positions, and local attribute insertion utility.

## Integration Points
The assist is a `refactor_rewrite("convert_for_loop_to_while_let")`. It integrates with local scope analysis for naming and with semantic resolution to choose direct iteration versus `into_iter`, `iter`, or `iter_mut`.

## Risks
Iterator acquisition is the core risk: incorrect detection can change ownership or borrowing behavior. Labels and attributes are manually reinserted and must remain attached to the resulting loop. The assist only rejects positions inside the body, so target range and insertion order must preserve formatting around the original loop.

## Test/Build Signals
Tests cover conversion from owned iterables, existing iterators, references with `iter`/`iter_mut`, label and attribute preservation, unique temporary naming, and non-applicability when the cursor is inside the loop body. Coverage markers track body-position rejection and already-iterator detection.
