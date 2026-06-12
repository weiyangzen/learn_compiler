# Research: sources/llvm-project/polly/test/CodeGen/out-of-scop-phi-node-use.ll

## Purpose
- checks values defined by PHIs inside/near the SCoP and used after leaving it

## Important APIs/Data Structures
- Defined API surface: `@lzmaDecode` (void return, 0 argument(s)).
- Memory modelling centers on 1 load(s).
- Relevant IR attributes/flags include `nounwind`, `uwtable`.
- Metadata-sensitive pieces include `!llvm.ident`.

## Control Flow
- The function body is split across 10 labelled IR blocks; notable labels include `entry`, `for.cond`, `_LZMA_C_RDBD`, `sw.bb.956`, `if.then.960`, `if.else.969`, `for.cond.981`, `for.cond.outer.outer.outer`.
- It uses 5 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 1 conditional branch(es).
- The IR includes 1 switch instruction(s), so generated code must preserve multi-way non-affine control.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- PHI remapping errors can silently change scalar values at region exits or across loop latches.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 6 check directive line(s).
- Generated-label checks mention `polly.exiting`, `polly.merge_new_and_old`.
