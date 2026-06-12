# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_different_sized_types.ll

## Purpose
- checks invariant loads where the same memory is observed through differently sized element types

## Important APIs/Data Structures
- Defined API surface: `@widget` (void return, 0 argument(s)).
- Named IR data structures: `%struct.hoge`.
- Memory modelling centers on 6 load(s), 1 store(s), 3 getelementptr expression(s), 1 alloca(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `nsw`, `uwtable`.
- Metadata-sensitive pieces include `!llvm.ident`, `!tbaa`.

## Control Flow
- The function body is split across 6 labelled IR blocks; notable labels include `bb`, `bb3`, `bb8`, `bb10`, `bb12`, `bb13`.
- Control transfers use 4 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-allow-differing-element-types`, `-polly-invariant-load-hoisting=true`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- Region replacement: checks mention `polly.split_new_and_old`, the join between original and generated control flow.
- Preload generation: `polly.preload.*` blocks are part of the expected generated CFG.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -S -polly-allow-differing-element-types < %s | FileCheck %s`
- FileCheck coverage: 4 check directive line(s).
- Generated-label checks mention `polly.access.tmp2`, `polly.access.tmp2.load`, `polly.preload.begin`.
