# Research: sources/llvm-project/polly/test/CodeGen/non-affine-dominance-generated-entering.ll

## Purpose
- checks dominance of generated entering blocks around non-affine control The local comments add context: llvm.org/PR25439 Scalar reloads in the generated entering block were not recognized as dominating the subregion blocks when there were multiple entering nodes. This.

## Important APIs/Data Structures
- Defined API surface: `@func` (void return, 1 argument(s)).
- Memory modelling centers on 1 load(s), 2 store(s).

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `entry`, `subregionA_entry`, `subregionA_if`, `subregionA_else`, `subregionB_entry`, `subregionB_if`, `subregionB_exit`, `return`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 3 conditional branch(es).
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
- FileCheck coverage: 6 check directive line(s).
- Generated-label checks mention `polly.cond`, `polly.stmt.subregionB_entry`, `polly.stmt.subregionB_entry.entry`, `polly.stmt.subregionB_entry.exit`.
