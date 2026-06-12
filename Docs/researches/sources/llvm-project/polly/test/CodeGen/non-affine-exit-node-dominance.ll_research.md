# Research: sources/llvm-project/polly/test/CodeGen/non-affine-exit-node-dominance.ll

## Purpose
- checks dominance for exit-node values produced around non-affine regions The local comments add context: llvm.org/PR25439 The dominance of the generated non-affine subregion block was based on the scop's merge block, therefore resulted in an invalid DominanceTree.

## Important APIs/Data Structures
- Defined API surface: `@func` (i32 return, 0 argument(s)).
- Memory modelling centers on 1 store(s).

## Control Flow
- The function body is split across 4 labelled IR blocks; notable labels include `entry`, `subregion_entry`, `subregion_if`, `subregion_exit`.
- Control transfers use 3 branch instruction(s), including 1 conditional branch(es).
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
- Generated-label checks mention `polly.stmt.polly.merge_new_and_old.exit`, `polly.stmt.subregion_entry`.
