# Research: sources/rust/compiler/rustc_mir_build/src/builder/expr/into.rs

## Purpose

`into.rs` lowers a THIR expression directly into an already allocated destination place. It is the main expression lowering sink for blocks, matches, conditionals, loops, calls, borrows, ADT construction, inline assembly, yields, diverging expressions, and fallback assignment from rvalues or places.

## Important APIs and Data Structures

- `Builder::expr_into_dest` is the central API: given a destination `Place`, input block, and `ExprId`, it emits MIR and returns the continuation block.
- `is_let` detects let-chain conditions nested through scopes.
- The lowering uses `BlockFrame`, `BlockAnd`, `SourceInfo`, `TerminatorKind`, `Rvalue`, `Operand`, `AggregateKind`, `UnwindAction`, `CallSource`, and match/scope helpers.
- Special handled forms include `LoopMatch`, intrinsics `write_via_move` and `write_box_via_move`, `ByUse`, `InlineAsm`, `Yield`, and `Reborrow`.

## Control Flow

`expr_into_dest` records subexpression context for non-block/scope expressions, then matches the THIR expression kind. Blocks delegate to `ast_block`, matches to match lowering, and if/logical operators build explicit branch and join blocks. Loops create a loop header with `FalseUnwind` and execute inside breakable scopes. `LoopMatch` combines loop, match, labeled-block, and const-continuable-scope lowering.

Function calls evaluate callee and arguments, record moved operands, terminate with `TerminatorKind::Call`, and continue in a fresh success block. Borrows and raw borrows compute places before assigning refs or raw pointers. ADT construction evaluates fields in source order, handles functional record update and default fields, records user type annotations, and writes an aggregate into the destination. Fallback cases either run statement lowering, copy/move from a place, or ask `as_local_rvalue` and assign the result.

## Dependencies

This file depends on THIR expression forms, MIR CFG construction, match lowering APIs, scope/breakable-scope machinery, type context and lang items, inline assembly types, type utilities, `as_operand`, `as_call_operand`, `as_place`, `as_rvalue`, `as_temp`, and `stmt_expr`.

## Integration Points

`as_temp` delegates to `expr_into_dest` to initialize temporaries, and many higher-level builders call it when they already have a destination local or projection. It also integrates with match lowering, loop/break lowering, call lowering, coroutine yield lowering, coverage for logical conditions, and the borrow checker through explicit move recording and generated refs.

## Risks

Because this file creates control-flow structure, incorrect targets or missing divergence marking can corrupt the CFG. Destination places are assumed uninitialized in many paths, but special intrinsics and assignment-like expressions have custom behavior. `LoopMatch` supports only selected state types and rejects guards. ADT functional update and default-field lowering must preserve field order, move semantics, and user type annotations. The fallback cases must remain consistent with `Category::of` to avoid recursion.

## Test/Build Signals

Signals include MIR tests for if/else joins, short-circuit operators, matches, loops and breaks, `LoopMatch`, calls and overloaded operators, tail-sensitive `become` via `stmt_expr`, borrows/raw borrows, ADT/FRU/default fields, inline asm targets, yields, `ByUse`, reborrows, and intrinsic lowering. Build failures can follow changes to `ExprKind`, `TerminatorKind`, inline asm operands, or aggregate construction APIs.
