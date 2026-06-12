# Research: sources/sparse/ssa.c

## Purpose
`ssa.c` promotes eligible local memory variables to Sparse pseudos and phi nodes. It reduces loads and stores to SSA-style values when types and visibility allow safe promotion.

## Important APIs/Data Structures
The exported API is `ssa_convert(struct entrypoint *ep)`. Internals operate on `struct symbol`, `struct basic_block`, `struct instruction`, pseudo user lists, dominance frontiers, per-basic-block `phi_map`, and global work lists `phis_all`, `phis_used`, and `stores`.

## Control Flow
`ssa_convert()` clears phi maps, iterates entrypoint accesses, calls `ssa_convert_one_var()` for each symbol, renames instructions, fills phi sources, then removes dead stores. `ssa_convert_one_var()` rejects volatile, addressable, nonlocal, static, or non-promotable variables; local single-block variables are rewritten directly, while multi-block variables get phi nodes at iterated dominance frontier blocks. `ssa_rename_insn()` updates the current definition map for stores and phis, and replaces matching loads with the current value or `undef`. `ssa_rename_phi()` inserts `OP_PHISOURCE` instructions in parent blocks.

## Dependencies
It depends on dominance and flowgraph helpers (`idf_compute`, `phi_map_lookup`, `phi_map_update`), linear IR constructors (`insert_phi_node`, `alloc_phisrc`, `link_phi`), simplifier replacement, and type predicates from `symbol.h`.

## Integration Points
SSA conversion runs after linearization and CFG setup. It feeds later simplification/CSE by eliminating memory traffic and exposing phi/select opportunities.

## Risks
Promotion is conservative but type-sensitive. `matching_load()` rejects size/offset mismatches, and a mismatch disables renaming for the variable. Struct/union promotability has special cases and FIXME notes. Correctness depends on dominance data and complete pseudo user lists.

## Test/Build Signals
Tests should include single-block locals, multi-block assignments requiring phis, volatile and address-taken variables that must not promote, struct/union scalar promotion cases, mismatched typed loads, and dead-store removal after promotion.
