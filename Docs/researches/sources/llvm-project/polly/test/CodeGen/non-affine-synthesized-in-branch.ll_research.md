# Research: sources/llvm-project/polly/test/CodeGen/non-affine-synthesized-in-branch.ll

## Purpose
- checks synthesized values that are only available in one branch of non-affine control The local comments add context: llvm.org/PR25412 %synthgep caused %gep to be synthesized in subregion_if which was reused for %retval in subregion_exit, even though it is not dominating subregion_exit.

## Important APIs/Data Structures
- Defined API surface: `@func` (double return, 1 argument(s)).
- Named IR data structures: `%struct.hoge`.
- Memory modelling centers on 2 load(s), 1 store(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`.

## Control Flow
- The function body is split across 4 labelled IR blocks; notable labels include `entry`, `subregion_entry`, `subregion_if`, `subregion_exit`.
- Control transfers use 3 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-process-unprofitable`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Non-affine region support integrates original branch structure with generated statement and exit handling.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -polly-process-unprofitable '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 4 check directive line(s).
- Generated-label checks mention `polly.stmt.polly.merge_new_and_old.exit`.
