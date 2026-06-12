# Research: sources/llvm-project/polly/test/CodeGen/invariant-load-preload-base-pointer-origin-first.ll

## Purpose
- guards the ordering between invariant preload generation and the base-pointer origin that the preload depends on The local comments add context: Check that we generate valid code as we did non preload the base pointer origin of %tmp4 at some point.

## Important APIs/Data Structures
- Defined API surface: `@RemoveConstraintVCG` (void return, 0 argument(s)).
- Global objects used by the test: `@TOP`, `@BOT`.
- Memory modelling centers on 10 load(s), 4 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`.

## Control Flow
- The function body is split across 21 labelled IR blocks; notable labels include `entry`, `for.cond.2.preheader`, `for.body.4`, `for.cond.8.preheader`, `for.body.11`, `land.lhs.true`, `if.then.20`, `lor.lhs.false.85`.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 18 branch instruction(s), including 15 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Pointer-valued SCEVs and base-pointer loads are sensitive to element type, address space, and byte-offset canonicalization.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true < %s`
- FileCheck coverage: 0 check directive line(s).
- There is no FileCheck assertion in this file; the lit command passing is the observable signal.
