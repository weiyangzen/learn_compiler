# Research: sources/llvm-project/polly/test/CodeGen/inv-load-lnt-crash-wrong-order-3.ll

## Purpose
- regresses an invariant-load-hoisting code generation crash caused by load/preload ordering in a reduced LNT case The local comments add context: This crashed our codegen at some point, verify it runs through.

## Important APIs/Data Structures
- Defined API surface: `@compute_colocated` (void return, 1 argument(s)).
- Named IR data structures: `%struct.colocated_params`, `%struct.storable_picture9`, `%struct.DecRefPicMarking_s`.
- Memory modelling centers on 15 load(s), 1 store(s), 6 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `uwtable`.

## Control Flow
- The function body is split across 10 labelled IR blocks; notable labels include `entry`, `for.body.393`, `if.then.397`, `if.then.463`, `if.else.476`, `if.end.501`, `if.then.511`, `if.else.524`.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 9 branch instruction(s), including 3 conditional branch(es).

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- OpenMP runtime lowering is part of the generated-code dependency surface.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.

## Risks
- The primary risk is a regression from valid reduced IR to a Polly crash or LLVM verifier failure.
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S -polly-invariant-load-hoisting=true < %s | FileCheck %s`
- FileCheck coverage: 1 check directive line(s).
- Generated-label checks mention `polly.start`.
