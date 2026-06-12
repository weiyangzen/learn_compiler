# Research: sources/rust/compiler/rustc_mir_build/src/builder/block.rs

## Purpose
This file lowers THIR block expressions and statements into MIR basic blocks, preserving scope, source-scope, drop, and breakable-block semantics.

## Important APIs/data structures
The main entry point is `Builder::ast_block`, which lowers a THIR `BlockId` into a destination `Place` starting from a `BasicBlock`. The internal `ast_block_stmts` handles statement lists, optional tail expressions, let scopes, `let...else`, source scopes, and implicit unit assignment. It uses `BlockAnd`, `BlockFrame`, `Scope`, `SourceInfo`, `LintLevel`, pattern helpers, and `CFG` operations.

## Control flow
`ast_block` enters the block's region scope and wraps targeted-by-break blocks in `in_breakable_scope`. `ast_block_stmts` iterates statements without recursive nesting. Expression statements are lowered in their statement scope. Plain `let` statements push a remainder scope, declare bindings, optionally lower the initializer into the pattern, or create storage/live/drop records for uninitialized bindings.

`let...else` is more complex: the else block is lowered first into a failure entry block ending in `Unreachable`; then bindings are declared, the initializer and pattern match are lowered, and the failure path jumps to the else entry. Remainder scopes are tracked so temporaries and extended temporaries drop at the right points.

After statements, the optional tail expression is lowered into the destination with a `TailExpr` block frame. If there is no tail expression and the destination is unit or opaque, an implicit unit assignment is emitted when reachable. Let scopes are popped in reverse and the original source scope is restored.

## Dependencies
The file depends on THIR `Block`, `StmtKind`, `PatKind`, MIR places/basic blocks/statements, region scopes, builder scope/drop APIs, match lowering helpers, and `ty` checks for unit and opaque destination types.

## Integration points
This is part of normal MIR construction for every block expression. It feeds later MIR passes, borrow checking, drop elaboration, coverage, diagnostics, and let-else behavior.

## Risks
Scope order is subtle, especially for `let...else` and extended temporaries. Incorrect source-scope restoration can affect lints and debug info. Missing implicit unit assignments can break opaque type inference for empty bodies. Incorrect block-frame pushes/pops can misclassify ignored tail results.

## Test/build signals
Relevant tests include block tail expression typing, let statements without initializers, `let...else`, breakable blocks, temporary lifetime extension, drop order, opaque return types with empty bodies, lints tied to source scopes, and MIR diff tests.
