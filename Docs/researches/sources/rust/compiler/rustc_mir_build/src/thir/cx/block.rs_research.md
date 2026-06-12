# Research: sources/rust/compiler/rustc_mir_build/src/thir/cx/block.rs

## Purpose

This file lowers HIR blocks and statements into THIR `Block` and `Stmt` records. It preserves lexical region information, unsafe-block classification, statement ordering, `let` initializer and `else` block structure, and statement/initializer scopes needed later by MIR construction and unsafe checking.

## Important APIs/Data Structures

- `impl ThirBuildCx<'tcx>` contains:
  - `pub(crate) fn mirror_block(&mut self, block: &'tcx hir::Block<'tcx>) -> BlockId`
  - `fn mirror_stmts(&mut self, block_id: hir::ItemLocalId, stmts: &'tcx [hir::Stmt<'tcx>]) -> Box<[StmtId]>`
- THIR structures built:
  - `Block`: records `targeted_by_break`, `region_scope`, `span`, mirrored statements, optional tail expression, and `BlockSafety`.
  - `Stmt`: either expression statements or `let` statements.
  - `StmtKind::Let`: stores remainder/init scopes, pattern, optional initializer, optional `else` block, HIR id, and span.
- Region structures:
  - `region::ScopeData::Node` for block/expression/initializer scopes.
  - `region::ScopeData::Remainder(FirstStatementIndex)` for the scope after a `let`.

## Control Flow

`mirror_block` eagerly lowers statements before the block expression. It constructs a THIR `Block` using the HIR block's local id as a node region scope, mirrors the optional tail expression, converts HIR block checking mode into `BlockSafety`, then pushes the block into `self.thir.blocks`.

`mirror_stmts` iterates HIR statements in order:

- Expression and semicolon statements become `StmtKind::Expr` with a node scope and mirrored expression.
- Item statements are ignored for MIR purposes.
- `let` statements build a remainder scope tied to the block and statement index, optionally mirror the `else` block, lower the pattern with type annotation, compute a span that includes the initializer when the initializer is in the same syntax context, mirror the initializer expression, and push a `StmtKind::Let`.

## Dependencies

- `rustc_hir` block, statement, local, and unsafe-source enums.
- `rustc_middle::middle::region` for lexical scope identities.
- `rustc_middle::thir` block, statement, and safety data structures.
- `ThirBuildCx` expression and pattern helpers: `mirror_expr` and `pattern_from_hir_with_annotation`.
- `rustc_index::Idx` for local-id handling.
- `tracing::debug` for pattern debug output.

## Integration Points

The generated THIR blocks feed MIR building, unsafe checking, tail-call checking, and pattern/match lowering. The `BlockSafety` value is consumed by `check_unsafety.rs` to distinguish safe blocks, explicit user unsafe blocks, and compiler-generated unsafe blocks. Region scopes generated here are later used by `builder/scope.rs` to schedule drops and map lexical lifetimes to MIR scopes.

## Risks

- Statement lowering must be eager enough to preserve lexical scoping; changing order can alter temporary lifetimes or drop placement.
- Incorrect `Remainder` scopes for `let` statements can affect borrow checking, storage lifetime, and diagnostics.
- Misclassifying compiler-generated unsafe blocks as explicit unsafe blocks would produce bad `unused_unsafe` lint behavior; misclassifying user unsafe blocks would skip safety context tracking.
- Ignoring HIR item statements is intentional for MIR construction; accidentally lowering them as executable statements would be incorrect.

## Test/Build Signals

- THIR/MIR build tests involving blocks, `let` statements, `let else`, unsafe blocks, compiler-generated unsafe blocks, and tail expressions exercise this lowering.
- Unsafe checking tests rely on the `BlockSafety` annotations produced here.
- Lifetime/drop tests involving temporaries in statement initializers and `let` remainders are important regression signals.
