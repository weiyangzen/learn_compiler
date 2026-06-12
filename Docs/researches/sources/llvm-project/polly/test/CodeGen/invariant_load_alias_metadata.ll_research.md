# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_alias_metadata.ll

## Purpose
- checks alias metadata emission around invariant-load hoisting in generated Polly IR The local comments add context: This test case checks whether Polly generates alias metadata in case of the ublas gemm kernel and polly-invariant-load-hoisting.

## Important APIs/Data Structures
- Defined API surface: `@nometadata` (void return, 1 argument(s)).
- Memory modelling centers on 4 load(s), 2 store(s).
- Relevant IR attributes/flags include `noalias`.
- Metadata-sensitive pieces include `!alias.scope`, `!noalias`.

## Control Flow
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 2 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- Alias-scope/noalias metadata is part of the observable contract.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Missing or misplaced metadata could alter downstream alias reasoning even when the generated instructions look structurally correct.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -S < %s | FileCheck %s`
- FileCheck coverage: 6 check directive line(s).
- Generated-label checks mention `polly.access.A.load`, `polly.alias.scope.MemRef_A`, `polly.alias.scope.MemRef_ptrA`, `polly.alias.scope.domain`.
