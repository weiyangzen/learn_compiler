# Research: sources/llvm-project/polly/test/CodeGen/non-affine-region-implicit-store.ll

## Purpose
- checks implicit store generation needed by non-affine region modelling The local comments add context: llvm.org/PR25438 After loop versioning, a dominance check of a non-affine subregion's exit node causes the dominance check to always fail any block in the scop. The.

## Important APIs/Data Structures
- Defined API surface: `@func` (void return, 0 argument(s)).
- Memory modelling centers on 1 load(s), 1 store(s).

## Control Flow
- The function body is split across 9 labelled IR blocks; notable labels include `entry`, `while.body`, `do.body`, `if_a`, `end_a`, `if_b`, `end_b`, `do.end`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 8 branch instruction(s), including 3 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Non-affine region support integrates original branch structure with generated statement and exit handling.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 4 check directive line(s).
- Generated-label checks mention `polly.a`, `polly.stmt.do.body.entry`, `polly.stmt.polly.merge_new_and_old.exit`.
