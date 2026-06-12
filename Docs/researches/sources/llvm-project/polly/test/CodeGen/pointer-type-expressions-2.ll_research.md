# Research: sources/llvm-project/polly/test/CodeGen/pointer-type-expressions-2.ll

## Purpose
- checks pointer-typed SCEV expressions in generated Polly code

## Important APIs/Data Structures
- Defined API surface: `@foo` (void return, 2 argument(s)).
- Memory modelling centers on 1 store(s), 1 getelementptr expression(s), 1 alloca(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`.

## Control Flow
- The function body is split across 3 labelled IR blocks; notable labels include `entry`, `body`, `exit`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 2 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-disable-output`, `-passes=polly-custom<ast>'`, `-passes=polly<no-default-opts>'`, `-polly-print-ast`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- Pointer-valued SCEVs and base-pointer loads are sensitive to element type, address space, and byte-offset canonicalization.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s` | `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s -check-prefix=CODEGEN`
- FileCheck coverage: 7 check directive line(s) with explicit prefix group(s) `CODEGEN`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
