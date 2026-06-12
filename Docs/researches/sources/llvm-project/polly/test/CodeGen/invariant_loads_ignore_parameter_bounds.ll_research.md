# Research: sources/llvm-project/polly/test/CodeGen/invariant_loads_ignore_parameter_bounds.ll

## Purpose
- checks that invariant-load handling does not over-constrain parameter bounds

## Important APIs/Data Structures
- Defined API surface: `@hoge` (void return, 0 argument(s)).
- Global objects used by the test: `@global`.
- Memory modelling centers on 6 load(s), 2 store(s), 1 getelementptr expression(s), 1 alloca(s).
- Relevant IR attributes/flags include `noalias`, `nsw`.
- Metadata-sensitive pieces include `!alias.scope`, `!noalias`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `bb`, `bb18`, `bb20`, `bb23`, `bb29`.
- Control transfers use 4 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-ignore-parameter-bounds`, `-polly-invariant-load-hoisting`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- Alias-scope/noalias metadata is part of the observable contract.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- Preload generation: `polly.preload.*` blocks are part of the expected generated CFG.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.
- Missing or misplaced metadata could alter downstream alias reasoning even when the generated instructions look structurally correct.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting -polly-ignore-parameter-bounds -S < %s | FileCheck %s`
- FileCheck coverage: 3 check directive line(s).
- Generated-label checks mention `polly.preload.begin`.
