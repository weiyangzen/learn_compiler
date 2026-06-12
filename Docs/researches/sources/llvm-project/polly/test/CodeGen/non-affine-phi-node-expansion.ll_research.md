# Research: sources/llvm-project/polly/test/CodeGen/non-affine-phi-node-expansion.ll

## Purpose
- checks expansion of PHI nodes inside non-affine regions during Polly code generation

## Important APIs/Data Structures
- Defined API surface: `@quux` (void return, 2 argument(s)).
- Named IR data structures: `%struct.wombat`.
- Memory modelling centers on 3 load(s), 1 store(s).
- Relevant IR attributes/flags include `nounwind`, `uwtable`.

## Control Flow
- The function body is split across 9 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb3`, `bb4`, `bb5`, `bb13`, `bb14`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 8 branch instruction(s), including 3 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Region replacement: checks mention `polly.split_new_and_old`, the join between original and generated control flow.
- Preload generation: `polly.preload.*` blocks are part of the expected generated CFG.
- Non-affine region support integrates original branch structure with generated statement and exit handling.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.
- PHI remapping errors can silently change scalar values at region exits or across loop latches.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 12 check directive line(s).
- Generated-label checks mention `polly.access.B`, `polly.access.B.load`, `polly.preload.begin`, `polly.split_new_and_old`, `polly.stmt.bb13.exit`, `polly.stmt.bb3`, `polly.stmt.bb3.entry`, `polly.stmt.bb4`.
