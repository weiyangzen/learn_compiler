# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/expr_ext.rs

## Purpose
This file adds hand-written extension methods for expression AST nodes that are difficult or inappropriate to generate mechanically.

## Important APIs/Data Structures
Important enums include `ElseBranch`, `ArrayExprKind`, `LiteralKind`, `BlockModifier`, and `CallableExpr`. Extension methods cover block-like expression detection, if-condition/branch extraction, unary and binary operator classification, range bounds, array repeat versus list classification, literal token/kind extraction, block modifiers and standalone checks, record expression parent lookup, macro definition token trees, and body accessors for closure/const/fn/static nodes.

## Control Flow
Expression helpers mostly inspect shallow child or token sequences. `IfExpr::condition` treats a leading block expression carefully so missing then-branches do not misclassify the condition. `BinExpr::op_details` scans child tokens and maps token kinds to `BinaryOp` variants. `RangeExpr` finds the range operator's child index and derives start/end bounds from nodes before and after it. `BlockExpr::modifier` checks modifier tokens in priority order: gen/async-gen, async, unsafe, try, const, label.

## Dependencies
The file depends on AST traits and generated node types, `SyntaxKind`, token macro `T!`, syntax nodes/tokens, AST operator enums, and private `support` helpers from `ast.rs`.

## Integration Points
These extensions are a primary ergonomic layer for analysis code that needs expression semantics from concrete syntax. They connect generated AST wrappers to semantic concepts such as operators, call-like expressions, block modifiers, and literal kinds.

## Risks
The helpers intentionally do shallow syntax inspection; malformed trees can produce `None` or surprising branch choices. Operator mappings must stay synchronized with parser token kinds. `Literal::token` unwraps after filtering attrs/trivia, assuming valid literal syntax contains a token. `BlockExpr::is_standalone` encodes parent-kind rules that can need updates when new expression forms are added.

## Test/Build Signals
Inline tests cover if-expression branch extraction with block conditions and nested if conditions, plus literal extraction when an attribute precedes the literal. Downstream semantic and assist tests provide broader coverage of operator and expression helper behavior.
