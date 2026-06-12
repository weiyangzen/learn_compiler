# Research: sources/rust-clippy/clippy_lints/src/multiple_unsafe_ops_per_block.rs

## Purpose
Implements `MULTIPLE_UNSAFE_OPS_PER_BLOCK`, a restriction lint that requires each unsafe block to contain at most one unsafe operation, supporting more precise safety justifications.

## Important APIs/Data Structures
`UnsafeExprCollector` stores `TyCtxt`, current `TypeckResults`, and a `FxHashMap<Span, &'static str>` of unsafe operation spans to note messages. It implements a nested-body visitor so closures or nested bodies can be typechecked correctly when traversed.

## Control Flow
`check_block` filters to non-expanded unsafe blocks and collects unsafe expressions inside. The collector ignores nested unsafe blocks, unwraps `await` desugarings, records inline asm, union field access, mutable static access/modification, raw pointer dereference, and unsafe function/method calls. Macro-expanded unsafe operations are grouped at the macro callsite. If more than one operation is found, the lint reports the block and attaches notes for each operation.

## Dependencies
The lint depends on rustc HIR block modes, expression kinds, type checking, function signatures, union/raw pointer/static resolution, `desugar_await`, and nested HIR visiting.

## Integration Points
It is registered with `declare_lint_pass!(MultipleUnsafeOpsPerBlock => [MULTIPLE_UNSAFE_OPS_PER_BLOCK])`. It complements rustc's `unsafe_op_in_unsafe_fn`, Clippy's unsafe documentation lints, and `unused_unsafe`.

## Risks
Unsafe-operation classification must track Rust language changes, especially around union field raw-addressing and async desugarings. Macro grouping intentionally counts a macro call as one operation, which can hide multiple expanded operations by design.

## Test/Build Signals
Tests should cover each unsafe operation kind, nested unsafe blocks, macros expanding to unsafe operations, `await`, mutable static assignment, raw pointer field chains, unsafe fn pointers, unsafe methods, closures inside unsafe blocks, and block span expansion.
