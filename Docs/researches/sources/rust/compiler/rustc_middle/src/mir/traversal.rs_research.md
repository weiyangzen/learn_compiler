# Research: sources/rust/compiler/rustc_middle/src/mir/traversal.rs

## Purpose

This file provides CFG traversal utilities for MIR `Body` basic blocks. It implements preorder, postorder, reverse postorder, reachability bitsets, and monomorphization-aware reachability. These utilities give MIR analyses and transformations consistent ways to iterate reachable blocks without duplicating traversal logic.

## Important APIs and Data Structures

- `Preorder<'a, 'tcx>` stores a `Body`, visited `DenseBitSet<BasicBlock>`, and `Vec<BasicBlock>` worklist. `preorder(body)` starts from `START_BLOCK`.
- `Postorder<'a, 'tcx>` stores an `IndexSlice` of basic blocks, visited set, DFS stack of `(BasicBlock, Successors<'a>)`, and optional `(TyCtxt<'tcx>, Instance<'tcx>)` for monomorphization-aware successor calculation.
- `postorder(body)` returns the cached reverse postorder in reverse order, rather than recomputing a postorder list.
- `reverse_postorder(body)` maps the `BasicBlocks` cached reverse postorder into `(BasicBlock, &BasicBlockData)` pairs.
- `reachable(body)` aliases preorder when order does not matter.
- `reachable_as_bitset(body)` consumes preorder and returns its visited set.
- `mono_reachable(body, tcx, instance)` returns a `MonoReachable<'a, 'tcx>` iterator.
- `mono_reachable_as_bitset` and `mono_reachable_reverse_postorder` provide collected monomorphization-aware forms.
- `MonoReachable<'a, 'tcx>` uses `DenseBitSet` for both visited and worklist because order is intentionally unspecified.

## Control Flow

`Preorder::next` pops a block from the vector worklist, skips blocks already inserted into `visited`, extends the worklist with terminator successors, and yields the block data. This is depth-first discovery order, with successor order affected by stack push/pop behavior.

`Postorder::new` visits the root and then calls `traverse_successor`. `visit` inserts a block into the visited set and pushes the block with either normal successors or monomorphization-aware successors. `traverse_successor` repeatedly examines the iterator at the top of the stack, takes successors from the back, and pushes unvisited successors until it reaches a node with no unvisited children. `Iterator::next` pops the completed top node, resumes traversal, and yields the popped block.

`reverse_postorder` delegates to the `BasicBlocks` CFG cache. `postorder` simply reverses that iterator. `MonoReachable::next` removes an arbitrary pending block from a bitset worklist, marks it visited, computes `data.mono_successors(tcx, instance)`, adds not-yet-visited targets, and yields the block.

## Dependencies

The file imports MIR and compiler context types through `super::*`. It depends on `Body`, `BasicBlockData`, `BasicBlock`, `START_BLOCK`, `DenseBitSet`, `IndexSlice`, `Successors`, `TyCtxt`, and `Instance`. It also depends on terminator successor behavior from `terminator.rs` and `BasicBlockData::mono_successors` from the broader MIR module.

## Integration Points

MIR analyses, optimizations, and validators use these traversals to process reachable blocks. `postorder` and `reverse_postorder` integrate with the `BasicBlocks` CFG cache. Monomorphization-aware traversals integrate with codegen and optimization scenarios where constant generic or trait-associated-constant conditions can make some branches unreachable for a specific `Instance`.

The `mono_reachable` documentation specifically mentions skipping false sides of `if <T as Trait>::CONST` and `Operand::RuntimeChecks`, so this file sits at the boundary between generic MIR and instance-specific MIR behavior.

## Risks

- `Preorder` and `Postorder` traverse only from `START_BLOCK`, so intentionally unreachable blocks are skipped unless callers use another mechanism.
- `Preorder::size_hint` and `Postorder::size_hint` are deliberately loose; callers must not treat them as exact counts.
- `Postorder` uses `next_back` on successor iterators, so traversal order depends on successor iterator implementation.
- `mono_reachable` allows false positives; it may visit blocks that are not actually reachable. Callers may use it to skip work but must not assume exact reachability.
- `MonoReachable` stores work in a `DenseBitSet`, so iteration order is unspecified and should not be used for deterministic layout-sensitive behavior.
- Traversals depend on terminator successor APIs staying correct for every terminator variant.

## Test and Build Signals

No tests are defined here. Build validation comes from iterator trait implementations and type compatibility with `Successors`. Functional validation is indirect through MIR dataflow, optimization, borrow-check, and codegen tests that rely on preorder/postorder/reverse-postorder behavior. The use of cached reverse postorder means CFG cache invalidation tests in surrounding MIR infrastructure are also relevant.
