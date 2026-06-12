# Research: sources/sparse/simplify.c

## Purpose
`simplify.c` performs local instruction simplification before and during Sparse's optimization passes. It folds constants, canonicalizes operations, removes dead instructions, simplifies phis/selects/branches, rewrites memory addressing, and raises repeat flags for CSE or CFG cleanup.

## Important APIs/Data Structures
The exported APIs are `simplify_instruction()`, `replace_with_pseudo()`, `kill_use()`, `remove_use()`, `kill_insn()`, and `remove_dead_insns()`. It operates on `struct instruction`, `pseudo_t`, `struct basic_block`, phi lists, pseudo user lists, opcode table flags, and repeat flags such as `REPEAT_CSE` and `REPEAT_CFG_CLEANUP`.

## Control Flow
`simplify_instruction()` first handles dead targets, commutative/compare canonicalization, generic binop/unop/associative simplifications, then dispatches by opcode for specialized cases. Arithmetic helpers fold constants, combine shifts and masks, distribute associative expressions, and simplify comparisons against boundaries. Phi helpers remove trivial phi cycles and convert suitable two-source phis into `select`. Branch helpers convert constant or redundant conditional branches into jumps and reduce switches/computed gotos when targets are known.

## Dependencies
It depends on linear IR definitions in `linearize.h`, expression and symbol types, flow utilities, and CFG helpers from `flow.h` and `flowgraph.h`. It also relies heavily on Sparse list macros, pseudo user tracking, opcode metadata, and diagnostic functions.

## Integration Points
Other passes call `simplify_instruction()` over IR instructions and act on returned repeat flags. `ssa.c` calls `replace_with_pseudo()` while promoting loads. CFG cleanup, CSE, dead-store removal, and branch conversion share instruction and pseudo mutation conventions from this file.

## Risks
Correctness depends on maintaining pseudo use lists whenever operands are replaced or killed. Many transforms require `one_use()` or dominance-like `can_move_to()` checks; missing those can duplicate side effects or reorder invalidly. Shift, sign-extension, and mask math are width-sensitive. Some code paths intentionally avoid warnings while CFG cleanup is pending.

## Test/Build Signals
Regression tests should cover constant folding, signed and unsigned compare boundaries, shift counts, phi simplification, select folding, load/store address offsets, computed goto reduction, and volatile/pure side-effect preservation. Assertions in phi and opcode handling are strong debug build signals.
