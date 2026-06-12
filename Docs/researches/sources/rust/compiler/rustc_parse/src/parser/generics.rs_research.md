# Research: sources/rust/compiler/rustc_parse/src/parser/generics.rs

## Purpose

`generics.rs` implements generic parameter and where-clause parsing for `rustc_parse::parser::Parser`. It parses lifetime, type, and const generic parameters; generic parameter lists; experimental function contracts; where predicates; and a targeted recovery path for tuple struct bodies accidentally written after a where clause. It also provides generic-versus-qualified-path disambiguation used by parser callers that see `<`.

## Important APIs/Data Structures

- `parse_generic_params()` parses comma-separated generic parameters inside `<...>`, including attributes and token collection.
- `parse_generics()` parses an optional full generic parameter list and returns `ast::Generics` with an initially empty `WhereClause`.
- `parse_lt_param_bounds()` parses lifetime outlives bounds such as `'a + 'b`.
- `parse_ty_param()` parses type parameters, optional `:` bounds, and optional default type values.
- `parse_const_param()` parses `const N: Ty` plus optional const default arguments.
- `recover_const_param_with_mistyped_const()` recovers `Const N: Ty` and similar casing mistakes when recovery is enabled.
- `parse_where_clause()` and `parse_struct_where_clause()` parse optional where clauses. The struct-specific variant can also recover an out-of-place tuple struct body.
- `parse_where_clause_common()` contains the shared where-clause loop.
- `parse_ty_where_predicate_kind()` parses type where predicates, optional higher-ranked binders, bounds, and equality predicates.
- `parse_ty_where_predicate_kind_or_recover_tuple_struct_body()` wraps type-predicate parsing with tuple-struct-body recovery.
- `parse_contract()`, `parse_contract_requires()`, and `parse_contract_ensures()` parse gated experimental `contract_requires` and `contract_ensures` syntax.
- `choose_generics_over_qpath()` implements lookahead-based disambiguation between generic parameter lists and qualified paths.
- `PredicateKindOrStructBody` is a local enum that lets the where-clause parser return either a normal `WherePredicateKind` or recovered tuple struct fields.

## Control Flow

Generic parameter parsing is entered through `parse_generics()`. It first recovers an invalid `::` before a function definition generic list, then checks for `<`. If `<` is present, it calls `parse_generic_params()`, expects a matching `>`, and builds an `ast::Generics` containing parsed parameters and an empty where clause. Without `<`, it returns an empty `Generics` with a zero-width span at the previous token.

`parse_generic_params()` temporarily sets `self.parsing_generics`, repeatedly parses outer attributes, and uses `collect_tokens()` around each parameter. The parameter loop accepts lifetime parameters, const parameters, and type parameters. Lifetime parameters may have `:` outlives bounds and reject default lifetime values like `= 'a`. Const parameters require a type after `:`, but recover `<const N>` by inserting an error type and suggesting a placeholder type. Type parameters parse identifier, optional bounds, and optional default type; they also diagnose `impl Trait` used as a type-parameter bound and recover mistyped `const`. Unexpected `Self`, attributes without parameters, and associated-type-bound-looking input receive targeted diagnostics.

Function contracts are parsed by `parse_contract()`, which delegates to `parse_contract_requires()` and `parse_contract_ensures()`. A requires block is split into declaration statements and a final expression, then the final expression is wrapped as a closure expression. Ensures parses a following expression. Both forms gate `contracts_internals`.

Where-clause parsing starts in `parse_where_clause_common()`. If no `where` keyword is present, it returns an empty clause. After `where`, it recovers a stray colon, handles experimental `where<...>` generics by parsing and erroring, then loops over predicates. Each predicate is token-collected with attributes. Lifetime predicates parse a lifetime, require `:`, and collect lifetime bounds. Type predicates call `parse_ty_where_predicate_kind_or_recover_tuple_struct_body()`, which usually delegates to `parse_ty_where_predicate_kind()`.

`parse_ty_where_predicate_kind()` greedily parses an optional higher-ranked binder, then parses a type valid for where clauses. A following `:` creates a `WhereBoundPredicate` with generic bounds. A following `=` or `==` creates a `WhereEqPredicate`. Otherwise it tries doubled-colon bound recovery and reports an unexpected token.

For tuple struct recovery, `parse_ty_where_predicate_kind_or_recover_tuple_struct_body()` snapshots when parsing a struct where clause and the next token is `(`. If the type-predicate parse fails, it tries parsing a tuple struct body from the snapshot. When the body is followed by a semicolon, EOF, or item-start token, it emits `WhereClauseBeforeTupleStructBody`, restores the snapshot, and returns the recovered field list instead of a predicate.

## Dependencies

The file depends on `rustc_ast` generic parameter, bound, type, where-clause, field, expression, and statement types. It uses `rustc_errors::PResult` and `Applicability` for recoverable parser diagnostics, `rustc_span` identifiers/symbols/spans, `thin_vec::ThinVec`, and parser support types from the parent module such as `Parser`, `ForceCollect`, `Trailing`, and `UsePreAttrPos`. It calls expression parsing for const defaults and contracts, type parsing for generic defaults and where predicates, attribute parsing for parameters and predicates, higher-ranked binder parsing, tuple struct body parsing, and generic-bound parsing. Diagnostics come from `crate::errors` and a few explicitly imported error structs.

## Integration Points

Item, impl, trait, function, type, and struct parsers use `parse_generics()` and later attach `parse_where_clause()` or `parse_struct_where_clause()` results. `parse_const_param()` feeds const generic defaults through `parse_const_arg()`, so expression/const-argument parsing participates in generic parameter parsing. `parse_ty_param()` and where-predicate parsing integrate with type parsing and generic-bound parsing. `choose_generics_over_qpath()` is an important integration point for ambiguous grammar contexts such as `impl <T> ...` versus qualified paths. Token collection preserves parameter and predicate tokens for later macro/attribute handling.

The struct-specific where parser returns both a `WhereClause` and optional recovered tuple struct fields, allowing outer item parsing to keep going after `struct S where T: U(i32);`-style ordering mistakes. Contract parsing integrates with block and expression parsing by turning a requires block's final expression into a closure-shaped AST node.

## Risks

The main risk is ambiguity around `<...>`: a small change to `choose_generics_over_qpath()` can redirect parsing between generic parameters and qualified paths. Generic parameter parsing also has many recovery branches that intentionally continue after invalid input; incorrect token consumption can affect later item parsing.

Lifetime, type, and const parameter syntax share the same comma-separated loop, so attribute handling, trailing commas, and `Self` recovery need to remain consistent. `impl Trait` bound recovery in `parse_ty_param()` uses parser snapshots and must restore state correctly after diagnostic probing. The tuple-struct recovery heuristic is intentionally conservative but can misfire if future syntax changes what can follow a parenthesized type predicate or tuple struct body. Contract parsing is gated and experimental, so AST shape and feature-gate spans may need updates as that syntax evolves.

## Test/Build Signals

Build signals include successful compilation of `rustc_parse` and parser consumers. Targeted parser/UI coverage should include empty and populated generic lists, attributes on generic parameters, lifetime outlives bounds, rejected lifetime defaults, type defaults, const parameters with missing types and defaults, mistyped `Const`, `Self` in generic parameters, `impl Trait` in type-parameter bounds, invalid associated-type-bound-looking generic input, stray `::` before function generics, where clauses with lifetime/type/equality predicates, higher-ranked where predicates, multiple where clauses, attributes and doc comments in where clauses, tuple struct body before/after where-clause recovery, `where<...>` diagnostics, and gated `contract_requires`/`contract_ensures` parsing.
