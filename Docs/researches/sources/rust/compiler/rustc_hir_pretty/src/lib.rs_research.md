# Research: sources/rust/compiler/rustc_hir_pretty/src/lib.rs

## Purpose

This file implements HIR pretty-printing by layering HIR-specific node traversal over the AST pretty-printer. It converts HIR nodes, items, expressions, patterns, types, generics, attributes, and inline assembly into source-like text for diagnostics and debugging.

## Important APIs and Data Structures

- Public string helpers: `id_to_string`, `attribute_to_string`, `ty_to_string`, `qpath_to_string`, `pat_to_string`, `expr_to_string`, and `item_to_string`.
- `print_crate` prints a whole HIR module while preserving comments from a `SourceMap`, filename, and input text.
- `State<'a>` wraps `pp::Printer`, optional `Comments`, an attribute lookup closure, and a `PpAnn` annotation hook.
- `PpAnn` provides `nested`, `pre`, and `post` hooks for fetching nested HIR bodies/items and annotating output.
- `AnnNode` and `Nested` enumerate printable HIR contexts exposed to annotation hooks.
- Large method families on `State` implement `print_item`, `print_expr`, `print_pat`, `print_type`, `print_fn`, `print_generic_args`, `print_where_clause`, and related helpers.

## Control Flow

Whole-crate printing creates a `State`, prints crate attributes as inner attributes, calls `print_mod`, drains remaining comments, and returns the printer buffer. Single-node helpers use `to_string`, which creates a comment-free `State` and invokes the relevant print method.

Printing is recursive and syntax-directed. `print_node` dispatches from `hir::Node` variants. Item, expression, pattern, and type printers match on HIR enum variants, emit tokens with precedence-aware parentheses, and call `ann.nested` when bodies or nested items must be fetched from the HIR context. Statement and expression helpers add semicolons only when HIR syntax requires them, and condition printers parenthesize cases that would parse ambiguously.

## Dependencies

The implementation depends on `rustc_ast_pretty::pp` and `pprust` for boxes, breaks, comments, literals, paths, macros, and shared print state behavior. It uses HIR node definitions, attributes, generic arguments, pattern/type variants, ABI names, AST parser precedence helpers, source-map comments, spans, identifiers, and symbols.

## Integration Points

Diagnostics in type checking and analysis can call the public `*_to_string` helpers to show HIR fragments. `PpAnn for &dyn HirTyCtxt` connects pretty-printing to HIR map lookup for nested items and bodies. `print_crate` integrates with source maps for comment preservation, while attribute lookup stays caller-provided through the `attrs` closure.

## Risks

Pretty-printing HIR is not guaranteed to reproduce compilable source: some nodes intentionally print placeholders such as `/*impl Trait*/`, `/* ARRAY EXPR */`, or `/*ERROR*/`, and isolated nodes may panic if they lack enough surrounding structure. Parentheses and semicolon logic is fragile because output must remain parseable-looking around casts, ranges, `let` expressions, closures, and struct literals. New HIR variants require updates here or diagnostics may panic or emit misleading text.

## Test/Build Signals

Signals include successful compilation of `rustc_hir_pretty`, diagnostics tests that compare pretty-printed HIR snippets, UI tests for expression precedence and suggestions, and whole-crate pretty-printing retaining comments without panics. Exhaustive match failures or panics on new HIR variants indicate missing pretty-printer coverage.
