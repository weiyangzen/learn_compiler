# Research: sources/llvm-project/polly/test/CodeGen/phi-defined-before-scop.ll

## Purpose
- checks PHI values defined before a SCoP and consumed inside generated code

## Important APIs/Data Structures
- Defined API surface: `@wobble` (void return, 0 argument(s)).
- Named IR data structures: `%struct.blam`, `%struct.wibble`.
- Global objects used by the test: `@global`.
- Memory modelling centers on 1 load(s), 1 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `uwtable`.
- Metadata-sensitive pieces include `!llvm.ident`, `!tbaa`.

## Control Flow
- The function body is split across 7 labelled IR blocks; notable labels include `bb`, `bb1`, `bb3`, `bb5`, `bb6`, `bb8`, `bb9`.
- It uses 3 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 6 branch instruction(s), including 2 conditional branch(es).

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
- FileCheck coverage: 4 check directive line(s).
- Generated-label checks mention `polly.exiting`, `polly.merge_new_and_old`, `polly.stmt.bb3`.
