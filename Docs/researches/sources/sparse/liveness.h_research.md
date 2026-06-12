# Research: sources/sparse/liveness.h

## Purpose
`liveness.h` declares pseudo-liveness and death-note analysis APIs for sparse linear IR.

## Important APIs/Data Structures
- Forward-declares `struct entrypoint`.
- Declares `clear_liveness()`, `track_pseudo_liveness()`, and `track_pseudo_death()`.

## Control Flow
No runtime control flow exists in the header. Implementations are in `liveness.c`.

## Dependencies
The header is self-contained except for the forward declaration.

## Integration Points
Optimizer or backend-style passes include this header to recompute BB `needs`/`defines` lists and insert `OP_DEATHNOTE` instructions.

## Risks
Callers must clear/recompute liveness after IR or CFG mutations. Death-note insertion should only happen when later passes expect those synthetic instructions.

## Test/Build Signals
Compile any pass including this header. Runtime checks should confirm `clear_liveness()` removes old data and recomputation reflects changed CFGs.
