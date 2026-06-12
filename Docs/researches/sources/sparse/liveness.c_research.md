# Research: sources/sparse/liveness.c

## Purpose
`liveness.c` computes inter-basic-block pseudo liveness and inserts death notes for pseudos. It tracks which pseudos are needed by successor blocks and which definitions must remain live across block boundaries.

## Important APIs/Data Structures
- Public APIs are `clear_liveness()`, `track_pseudo_liveness()`, and `track_pseudo_death()`.
- Uses `basic_block.needs` and `basic_block.defines` pseudo lists.
- `track_instruction_usage()` maps each opcode to pseudo definitions and uses.
- Inline asm liveness is handled by `asm_liveness()` over asm input/output constraints.
- Death notes are emitted as `OP_DEATHNOTE` instructions.

## Control Flow
`track_pseudo_liveness()` first scans every live instruction to populate per-BB needs/defines, then repeatedly propagates needs backward through parents until fixed point, then prunes definitions not needed by children. `track_pseudo_death()` checks phi-use structure, then walks each block backward from child needs, recording first uses not already live and inserting `OP_DEATHNOTE` before the instruction where the pseudo dies.

## Dependencies
It depends on parse/expression/linearize IR definitions and flow helpers. It uses asserts to enforce expected phi-source structure.

## Integration Points
Flow simplification uses liveness-derived `needs` and `defines` in `flow.c` to decide whether branch/BB rewrites are safe. Register allocation or codegen-style passes can use death notes and live-out data.

## Risks
- Phi nodes are special: their sources conceptually belong to predecessor blocks, so generic use/def tracking is insufficient without `phi_defines()`.
- Only `PSEUDO_REG` and `PSEUDO_ARG` are trackable; changing pseudo semantics requires updating `trackable_pseudo()`.
- Death note insertion mutates instruction lists during reverse iteration and must preserve iterator correctness.
- Inline asm memory outputs count as uses, while register outputs count as defs.

## Test/Build Signals
Tests should include straight-line blocks, diamonds with phis, loops, calls, asm constraints, returns, computed gotos, and stores/loads. Flow optimization should behave differently before/after `track_pseudo_liveness()` when block dependencies exist.
