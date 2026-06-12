# Research: sources/llvm-project/polly/test/CodeGen/multidim_alias_check.ll

## Purpose
- checks alias checking for multidimensional array accesses

## Important APIs/Data Structures
- Defined API surface: `@init_array` (void return, 3 argument(s)).
- Memory modelling centers on 2 store(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `entry`, `for.body`, `for.body27`, `for.cond.loopexit`, `for.end40`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- Multidimensional layout reconstruction can use the wrong element size or alias extent if shape information is mismatched.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' < %s`
- FileCheck coverage: 5 check directive line(s).
- Generated-label checks mention `polly.access.A`, `polly.access.add.A`, `polly.access.mul.A`, `polly.access.sext.A`.
- There is no FileCheck assertion in this file; the lit command passing is the observable signal.
