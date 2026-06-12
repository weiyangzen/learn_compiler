# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/hir.rs

## Purpose

`hir.rs` defines the pre-type HIR representation for expressions, patterns, statements, literals, labels, inline assembly, closures/coroutines, and related IDs. The representation is identity-based, syntax-independent except through side maps, unresolved, and partially desugared.

## Important APIs and Data Structures

- ID aliases: `ExprId`, `PatId`, `BindingId`, `LabelId`, and `ExprOrPatId`.
- Literal model: `Literal`, `LiteralOrConst`, and `FloatTypeWrapper` to preserve float text and avoid double rounding.
- Expression model: `Expr` variants for paths, control flow, blocks, calls, match, records, field/index/await/cast/ref/unary/binary/assignment/range/closure/tuple/array/literal/asm/offset-of, and missing/underscore placeholders.
- Statement and item model: `Statement::{Let, Expr, Item}` and `Item::{MacroDef, Other}`.
- Inline assembly model: `InlineAsm`, `InlineAsmKind`, `AsmOptions`, `AsmOperand`, and `InlineAsmRegOrRegClass`.
- Closure/coroutine model: `ClosureKind`, `CoroutineKind`, `CoroutineSource`, `CaptureBy`, and `Movability`.

## Control Flow

This file is mostly data definitions. Runtime behavior appears in conversion and helper methods: `Literal::from(ast::LiteralKind)` lowers parsed literals; `Literal::negate` handles integer negation; `Expr::precedence` maps HIR expressions to syntax precedence for pretty-printing; `AsmOptions::human_readable_names` expands bitflags; `AsmOperand::reg` and `is_clobber` classify assembly operands; `ExprOrPatId` exposes typed accessors.

## Dependencies

The module depends on `hir_expand::Name` and macro IDs, interned symbols, `la_arena::Idx`, rustc APFloat wrappers, syntax AST operators/literals, builtin integer/float type enums, expression-store paths/hygiene, type refs, `BlockId`, `Mutability`, and `Rawness`.

## Integration Points

Lowering code populates these structures in `ExpressionStore`/`Body`. `pretty.rs` consumes nearly every variant for debug output, `scope.rs` walks expression and pattern structures to compute lexical scopes, and type inference/name resolution later interpret unresolved paths, type refs, labels, and bindings.

## Risks

Changing enum variants or precedence can affect lowering, pretty output, inference, and tests across rust-analyzer. Float literals intentionally keep textual storage; replacing that with primitive floats could break equality and precision. Assignment uses a `PatId` target to support destructuring assignment, so treating it as a normal expression LHS would lose semantics. Inline assembly options have flavor-specific constraints outside this file.

## Test/Build Signals

Signals include successful compilation of all expression-store consumers and passing body pretty-print/lowering tests. Specific coverage comes from precedence tests, range-bound expression tests, destructuring assignment tests, inline assembly build coverage, literal lowering through parser fixtures, and scope tests that rely on expression and pattern traversal.
