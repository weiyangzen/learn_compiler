# Research: sources/rust/compiler/rustc_ast_lowering/src/block.rs

## Purpose
This file lowers AST blocks, statements, local `let` bindings, and block safety modes into HIR. It also separates a block's final tail expression from ordinary statements.

## Important APIs/Data Structures
- `LoweringContext::lower_block` allocates a lowered `hir::Block`.
- `lower_block_noalloc` constructs a `hir::Block` from a known HIR id.
- `lower_stmts` returns a HIR statement slice plus an optional tail expression.
- `lower_local` lowers AST `Local` into `hir::LetStmt`.
- `lower_block_check_mode` maps AST `BlockCheckMode` to HIR block mode.

## Control Flow
`lower_block` lowers the AST block id, delegates to `lower_block_noalloc`, and arena-allocates the result. `lower_stmts` iterates statements with slice pattern matching: `let` statements lower locals and alias statement attributes to the local HIR id, item statements can expand into multiple HIR item refs, expression statements become the tail expression only when last, semicolon expressions always become HIR statements, empty statements are dropped, and macro calls are expected to be gone. `lower_local` lowers optional type, initializer, pattern, `let-else` block, attrs, and spans.

## Dependencies
The module depends on AST block/local/statement types, HIR block and statement types, `rustc_hir::Target` for statement attributes, `rustc_span::sym` for feature gating, and `smallvec` for statement accumulation.

## Integration Points
Expression, item, function-body, contract, and delegation lowering all rely on block lowering. Attribute aliasing connects AST statement attributes to lowered HIR nodes. `impl_trait_in_bindings_ctxt` connects local binding types to the `impl_trait_in_bindings` feature gate.

## Risks
Tail-expression detection is order-sensitive and affects function/block type semantics. Item lowering can produce multiple HIR statements, so HIR ids for subsequent generated refs must be fresh. Macro-call statements should have been expanded earlier; encountering one here is a compiler invariant violation. Let-else lowering must preserve the `else` block and attributes accurately.

## Test/Build Signals
Parser/lowering tests for block expressions, tail expressions, let statements, let-else, item statements inside blocks, unsafe blocks, and impl Trait in bindings exercise this path. A compiler build catches HIR shape changes.
