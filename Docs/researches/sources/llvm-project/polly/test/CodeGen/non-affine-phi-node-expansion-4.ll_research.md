# Research: sources/llvm-project/polly/test/CodeGen/non-affine-phi-node-expansion-4.ll

## Purpose
- checks expansion of PHI nodes inside non-affine regions during Polly code generation The local comments add context: The interesting instruction here is %val2, which does not dominate the exit of the non-affine region. Care needs to be taken when code-generating this write. Specifically, at some point we modeled this scalar write, which we tried to.

## Important APIs/Data Structures
- Defined API surface: `@foo` (void return, 3 argument(s)).
- Memory modelling centers on 1 store(s).

## Control Flow
- The function body is split across 6 labelled IR blocks; notable labels include `entry`, `loop`, `branch1`, `branch2`, `backedge`, `exit`.
- It uses 3 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 3 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Non-affine region support integrates original branch structure with generated statement and exit handling.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.
- PHI remapping errors can silently change scalar values at region exits or across loop latches.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 11 check directive line(s).
- Generated-label checks mention `polly.merge`, `polly.stmt.backedge.exit`, `polly.stmt.branch1`, `polly.stmt.branch2`, `polly.stmt.loop`.
