# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/generic_params.rs

## Purpose
This file parses generic parameter lists, lifetime/type/const parameters, bounds, precise capturing `use<...>` bounds, and where clauses.

## Important APIs and data structures
- `opt_generic_param_list` and `generic_param_list` parse `<...>` parameter lists.
- `bounds`, `bounds_without_colon`, and `bounds_without_colon_m` parse type-bound lists.
- `opt_where_clause` parses `where` clauses.
- Private helpers parse `lifetime_param`, `type_param`, `const_param`, `type_bound`, `path_type_bound`, and `where_predicate`.
- `GENERIC_PARAM_FIRST` identifies lifetime, type, and const parameter starts.

## Control flow
Generic parameter lists use shared `delimited`, allowing attributes before each parameter. Parameter dispatch is by current token: lifetime, identifier, or `const`. Bounds parse repeated `type_bound` separated by `+`; each bound may be parenthesized, lifetime, higher-ranked via `for`, precise capture via `use<...>`, or path-like with optional `const`, `async`, and `?` modifiers. Where clauses loop predicates until delimiters or invalid starters.

## Dependencies
The module depends on attributes, generic args for const defaults, paths and types for bound parsing, item token-tree parsing for macro-call recovery in bounds, and shared name/lifetime helpers.

## Integration points
Item grammars call generic parameter and where-clause parsers for functions, ADTs, traits, impls, type aliases, and consts. Type grammar uses bounds for trait objects and impl Trait. Generic args and params are mutually connected through const defaults.

## Risks
Bounds are syntactically rich and include unstable/contextual forms like `[const]`, `const`, `async`, and precise captures. Where predicate detection must avoid treating `impl` as a predicate starter. Macro calls are explicitly disallowed in type bounds and recovered as errors, which must stay consistent with Rust grammar.

## Test/build signals
Inline tests cover generic parameter recovery, attributes, defaults, const params, lifetime/type bounds, precise capturing, const/async trait bounds, macro-call recovery, and where clauses. Item/type parser fixtures provide broad coverage.
