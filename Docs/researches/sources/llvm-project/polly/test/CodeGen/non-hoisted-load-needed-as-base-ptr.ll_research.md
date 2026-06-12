# Research: sources/llvm-project/polly/test/CodeGen/non-hoisted-load-needed-as-base-ptr.ll

## Purpose
- checks code generation when a non-hoisted load is still needed as a base pointer

## Important APIs/Data Structures
- Defined API surface: `@AllocUnitsRare` (void return, 2 argument(s)).
- Named IR data structures: `%struct.1`, `%struct.2`, `%struct.3`, `%struct.4`.
- Memory modelling centers on 2 load(s), 1 store(s), 4 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`.
- Metadata-sensitive pieces include `!tbaa`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `entry`, `do.body`, `do.end`, `if.then.i`, `SplitBlock.exit`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-aa-pipeline=tbaa`, `-disable-output`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- The main risk is semantic drift between the original reduced IR and Polly's generated replacement region.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -aa-pipeline=tbaa '-passes=polly<no-default-opts>' -disable-output %s`
- FileCheck coverage: 0 check directive line(s).
- The test is primarily a no-crash/no-verifier-failure compile signal because output is disabled.
- There is no FileCheck assertion in this file; the lit command passing is the observable signal.
