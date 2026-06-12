# Research: sources/sparse/unssa.c

## Purpose
Translates Sparse's SSA-form linear IR back into ordinary copy-based form by replacing phi nodes and phi sources with temporaries and copy instructions.

## Important APIs/Data Structures
Exports `unssa(struct entrypoint *ep)`. Important internals are `simplify_phi_node()`, `replace_phi_node()`, and `rewrite_phi_bb()`, operating on `struct instruction`, `struct basic_block`, `pseudo_t`, and pseudo user lists.

## Control Flow
`unssa()` walks every basic block in an entrypoint. Each live `OP_PHI` is assigned a fresh temporary. Phi sources are rewritten from `OP_PHISOURCE` to `OP_COPY` targeting that temporary; some copies are eliminated by redirecting single-use register definitions. The phi itself becomes a copy from the temporary to the original target unless simplification removed it.

## Dependencies
Depends on `lib.h`, `linearize.h`, `allocate.h`, `flow.h`, and assertions. It uses list iteration macros, pseudo allocation/use helpers, user counts, and instruction killing from the linear IR/flow layers.

## Integration Points
`test-unssa` invokes this pass before printing lowered basic blocks; backend or analysis paths that require non-SSA linear IR can use the same exported function.

## Risks
Correctness relies on every phi operand having an `OP_PHISOURCE` definition and on pseudo user rewrites preserving semantics. The simple method may produce extra copies and only performs limited elimination.

## Test/Build Signals
The `test-unssa` driver and validation files that dump or compare lowered IR after phi removal are the direct signals.
