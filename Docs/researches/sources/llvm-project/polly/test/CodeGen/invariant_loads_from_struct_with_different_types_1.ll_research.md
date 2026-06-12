# Research: sources/llvm-project/polly/test/CodeGen/invariant_loads_from_struct_with_different_types_1.ll

## Purpose
- checks invariant loads from struct fields that have different LLVM element types The local comments add context: Check we do not crash even though we pre-load values with different types from the same base pointer.

## Important APIs/Data Structures
- Defined API surface: `@ff_iir_filter` (void return, 3 argument(s)).
- Named IR data structures: `%struct.FFIIRFilterCoeffs.0.3.6.12.15.27.36.54.57.84.87.90`.
- Memory modelling centers on 4 load(s), 1 store(s), 3 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`.

## Control Flow
- The function body is split across 3 labelled IR blocks; notable labels include `entry`, `for.body.38`, `if.end.325`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 2 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true < %s`
- FileCheck coverage: 0 check directive line(s).
- There is no FileCheck assertion in this file; the lit command passing is the observable signal.
