# Research: sources/rust/compiler/rustc_mir_build/src/thir/print.rs

## Purpose
This file provides debug formatting for THIR. It can render a structured tree rooted at a body expression or a flat debug dump of the whole THIR allocation. The output is intended for compiler debugging rather than end-user diagnostics.

## Important APIs and Data Structures
`thir_tree(tcx, owner_def)` calls THIR body construction, steals the THIR, and prints a custom indented tree through `ThirPrinter`.

`thir_flat(tcx, owner_def)` calls THIR body construction and returns the pretty `Debug` representation of the stolen THIR.

`ThirPrinter` stores a borrowed `Thir` and an output `String`. It implements `std::fmt::Write` so helper macros can write into the buffer.

Printer methods cover params, blocks, statements, expressions, expression kinds, ADT expressions, FRU info, arms, patterns, pattern extras, pattern kinds, closures, inline asm expressions, and inline asm operands.

## Control Flow
`thir_tree` and `thir_flat` both call `super::cx::thir_body`. On errors they return the string `"error"`. On success they call `steal()` on the `Steal<Thir>`, so these debug APIs consume the query result.

`ThirPrinter::print` prints parameters first, then the body expression. Recursive methods follow ids into `thir.blocks`, `thir.stmts`, `thir.exprs`, and `thir.arms`.

`print_expr_kind` has a large match over THIR `ExprKind` variants. Each branch prints important fields and recursively prints child expressions, blocks, or arms. `print_pat_kind` similarly matches every `PatKind` and recursively prints subpatterns.

Inline asm and closures have dedicated methods because they contain nested operand/upvar/fake-read structures.

## Dependencies
This file depends on `rustc_middle::thir` node definitions, `rustc_middle::ty` ADT metadata, `TyCtxt`, and `LocalDefId`. It uses the THIR builder in `super::cx` rather than an already-provided THIR.

It depends on `Debug` formatting for most compiler-internal ids, types, spans, ADT flags, inline asm components, and user type annotations.

## Integration Points
The public functions are debugging hooks for compiler developers and tests that need textual THIR output. They integrate directly with the same THIR body query used by MIR construction and match checking.

The printer reflects the shape of `rustc_middle::thir`; whenever THIR gains or changes variants, this file needs updates to keep tree output useful and exhaustive.

## Risks
Because `thir_tree` and `thir_flat` call `steal()`, using them in the wrong query context can consume THIR before another consumer expects it. They should remain debug-oriented.

The custom output is not a stable format. Small formatting changes can break tests that compare dumps. Some fields are summarized or omitted, such as details in `Reborrow`, so the tree is not a complete serialization.

Large or deeply nested THIR bodies can produce large strings. The printer does not use `ensure_sufficient_stack`.

## Test and Build Signals
Build failures will occur when new `ExprKind`, `PatKind`, `StmtKind`, inline asm operands, or ADT expression fields are added and the match statements become non-exhaustive.

Useful tests are THIR dump tests and compiler debugging tests that compare tree or flat output. Changes to formatting, order, or included fields should be treated as intentional output changes.
