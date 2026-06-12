# Research: sources/sparse/simplify.h

## Purpose
`simplify.h` is the small public interface for Sparse's instruction simplifier.

## Important APIs/Data Structures
It includes `linearize.h` for `struct instruction` and `pseudo_t`, then declares `simplify_instruction(struct instruction *insn)` and `replace_with_pseudo(struct instruction *insn, pseudo_t pseudo)`.

## Control Flow
There is no executable control flow in this header. Consumers include it to invoke the simplifier on individual linear IR instructions or to replace an instruction's target with an existing pseudo and kill the original instruction.

## Dependencies
The header depends directly on linear IR definitions. Its implementation lives in `simplify.c`.

## Integration Points
`ssa.c` includes this header so SSA renaming can rewrite loads to pseudos. Optimization drivers include it to run per-instruction simplification.

## Risks
The interface is intentionally narrow; callers that mutate instructions directly must still preserve pseudo use lists. `replace_with_pseudo()` has side effects beyond a simple assignment because it converts users and kills the instruction.

## Test/Build Signals
Build failures here indicate missing `linearize.h` definitions or mismatched implementation signatures. Runtime validation is through callers that include the header, especially SSA and simplification passes.
