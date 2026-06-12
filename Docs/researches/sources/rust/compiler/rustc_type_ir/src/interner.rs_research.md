# Research: sources/rust/compiler/rustc_type_ir/src/interner.rs

## Purpose

`interner.rs` defines the central `Interner` trait: the abstraction that lets type IR be shared across rustc and rust-analyzer while each supplies its own storage, IDs, queries, formatting, and solver hooks. It also provides iterator collection helpers and adapts an interner to the solver search graph context.

## Important APIs/Data Structures

- `Interner` has associated types for all definition IDs, spans, args, terms, types, consts, regions, predicates, clauses, opaques, canonical variables, external constraints, tracked query data, ADT metadata, features, lang items, probes, and unsizing params.
- Required methods cover allocation (`mk_args`, `mk_type_list_from_iter`, `mk_external_constraints`), item metadata (`generics_of`, `type_of`, `adt_def`, bounds/predicates), solver caches, lang-item lookup, impl iteration, trait properties, opaque discovery, proof-tree evaluation, and formatting support via `IrPrint`.
- `CollectAndApply<T, R>` optimizes applying a slice-consuming function to an iterator, with infallible and fallible implementations.
- `impl<I: Interner> search_graph::Cx for I` connects the interner to the search graph cache.

## Control Flow

`Interner` is primarily a trait contract. `CollectAndApply` has active control flow: it specializes the first zero through nine iterator elements to avoid heap allocation for common short argument lists, then falls back to collecting into a `Vec`. The fallible implementation returns early on the first error and only invokes the callback after successful collection.

## Dependencies

The trait depends on the local inherent traits, printing traits, relation and folding traits, language item enums, solver types, search graph APIs, dense bit sets, AST movability, and visitor result plumbing.

## Integration Points

Every listed module in this work item relies on `Interner` either directly or through `inherent::*`. It is the root contract for constructing type IR, querying compiler metadata, invoking solver caches, performing lang-item-sensitive logic, and converting generic iterators into interned lists.

## Risks

The interner contract is very broad, so implementors can easily violate assumptions that generic algorithms rely on. ID conversion traits must not be misused as semantic tests, as comments note rustc conversions often always succeed. `CollectAndApply` is performance-sensitive and stack-array-heavy; changes must preserve callback behavior for empty, short, long, and fallible iterators.

## Test/Build Signals

Builds of rustc and rust-analyzer interners are the main compatibility signal. Solver cache tests, lang-item lookup tests, generic-argument construction tests, proof-tree evaluation, and short/long iterator paths for `mk_args_from_iter` and `mk_type_list_from_iter` provide behavioral coverage.
