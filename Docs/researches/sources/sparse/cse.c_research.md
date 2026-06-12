# Research: sources/sparse/cse.c

## Purpose

`cse.c` implements common subexpression elimination over Sparse's linearized instruction flow. It hashes CSE-eligible instructions during collection and later eliminates duplicates when dominance or a simple common-parent case proves reuse is valid.

## Important APIs/Data Structures

- `cse_collect(struct instruction *insn)` hashes and stores candidate instructions.
- `cse_eliminate(struct entrypoint *ep)` sorts hash buckets and tries to combine equivalent instructions.
- `insn_hash_table[256]` holds candidate instruction lists.
- `insn_compare()` defines semantic equality for supported opcodes, including commutative binops and sorted phi-lists.
- `phi_compare()` and `phi_list_compare()` compare phi source definitions by source pseudo and basic block.

## Control Flow

During collection, only selected opcodes are hashed: arithmetic/logical/comparison operations, floating-point ops, unary ops, labels, constants, casts, and phi nodes. Elimination iterates hash buckets, sorts candidates, compares adjacent instructions, and calls `try_to_cse()` for equal pairs. If two equivalent instructions are in the same block, the later one is replaced by the earlier target. If one block dominates the other, the dominated instruction is replaced. If the two blocks share one trivial parent, one instruction is moved to that parent and the other is replaced.

## Dependencies

The file includes `parse.h`, `expression.h`, `flowgraph.h`, `linearize.h`, `flow.h`, and `cse.h`. It depends on instruction opcodes, pseudo definitions, basic block lists, dominance queries through `domtree_dominates()`, list sorting, instruction insertion/removal, `convert_instruction_target()`, `kill_instruction()`, and `repeat_phase`.

## Integration Points

`cse_collect()` is intended to be called while instructions are walked or built. `cse_eliminate()` operates at `struct entrypoint` scope after enough CFG and dominance information exists. When it kills an instruction it sets `repeat_phase |= REPEAT_CSE`, indicating surrounding optimization machinery should rerun relevant phases.

## Risks

The pass handles only pure-looking instructions listed in `cse_collect()` and deliberately ignores memory, calls, branches, and other effectful operations. Cross-block handling is conservative but the trivial common-parent motion changes block ownership and instruction order, so it depends on side-effect-free candidates and correct dominance data. Phi comparison skips `VOID` and phis without definitions; unusual phi forms may miss opportunities or compare unexpectedly. Hash buckets are global static state and must be fully freed by `cse_eliminate()`.

## Test/Build Signals

Good tests construct linearized functions with duplicate arithmetic in one block, dominated blocks, non-dominated sibling blocks, commutative operand order, casts with different original sizes, and phi lists. Signals include removed duplicate instructions, target rewrites, no CSE across unsafe opcodes, and stable output after repeated CSE phases.
