# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/pretty.rs

## Purpose

`pretty.rs` pretty-prints lowered HIR expression stores, bodies, variant fields, paths, signatures, patterns, type refs, generic arguments, and type bounds. It is primarily a debugging and test oracle layer for the expression-store HIR: callers pass database-backed IDs plus an `ExpressionStore`/`Body`, and receive stable textual output.

## Important APIs and Data Structures

- Public entry points include `print_body_hir`, `print_variant_body_hir`, `print_signature`, `print_path`, `print_struct`, `print_function`, `print_expr_hir`, and `print_pat_hir`.
- `LineFormat` controls output spacing as one-line, newline, or indentation-sensitive mode.
- Internal `Printer<'a>` carries `db`, `store`, output buffer, indentation level, line-format mode, and `Edition`.
- Helper macros `w!` and `wln!` centralize fallible `fmt::Write` calls and line emission.
- The printer consumes many HIR structures: `Expr`, `Pat`, `Statement`, `Literal`, `Path`, `GenericArgs`, `GenericArg`, `TypeRef`, `TypeBound`, `LifetimeRef`, `GenericParams`, `FunctionSignature`, and `StructSignature`.

## Control Flow

Top-level functions construct a `Printer` with the correct store and header, then dispatch to `print_expr`, `print_pat`, `print_type_ref`, or signature-specific routines. Function bodies print parameters first, including optional `self`, then the body root expression; const/static bodies append semicolons.

Expression printing is a large match over `Expr` variants. It uses `Expr::precedence()` to decide parenthesization, emits structured forms for calls, method calls, blocks, matches, records, ranges, closures, arrays, assignment, inline builtins, and control-flow expressions, and recursively prints child IDs through the store. Pattern printing similarly handles bind, tuple, record, path, slice, range, box/ref/or, const block, and missing patterns. Type printing covers path-like types, references/raw pointers, arrays/slices, fn pointers, impl/dyn trait bounds, tuple/unit, params, placeholders, and error placeholders.

## Dependencies

The file depends on `DefDatabase` lookups, `hir_expand` path kinds and `Lookup`, syntax precedence and AST operator display, `span::Edition`, `itertools::Itertools`, `rustc_abi::ExternAbi`, `item_tree` visibility and field shape data, signature records, HIR generics/type refs, and expression-store path/generic structures.

## Integration Points

Pretty output is used by expression-store body/signature tests as the expected representation of lowering. `Body::pretty_print` and signature/variant tooling can use these functions to inspect HIR without resolving names. The file also ties signatures and field stores to expression-store printing by using `GenericParams::of`, `StructSignature::of`, `FunctionSignature::of`, and variant field stores.

## Risks

The printer is not a parser-preserving formatter; it emits a diagnostic/debug representation, so small formatting changes can break expect tests. Precedence handling is subtle for binary, range, cast, assignment, closure, and jump expressions. Some `GenericDefId` cases are still `unimplemented` strings in `print_signature`. The code assumes IDs are valid for the provided store; mixing stores and IDs would panic or print incorrect data.

## Test/Build Signals

Build signals are normal hir-def crate compilation plus warning tolerance for `#![allow(dead_code)]`. Test signals are the expect tests in `expr_store/tests/body.rs`, `expr_store/tests/body/block.rs`, and `expr_store/tests/signatures.rs`, especially cases for precedence, format-args desugaring, impl-trait signatures, ABI printing, skipped bodies, and pattern regression output.
