# Research: sources/llvm-project/polly/test/CodeGen/multiple-codegens.ll

## Purpose
- checks that running code generation more than once on the same IR remains stable The local comments add context: llvm.org/PR34441 Properly handle multiple -polly-scops/-polly-codegen in the same RegionPassManager. -polly-codegen must not reuse the -polly-ast analysis the.

## Important APIs/Data Structures
- Defined API surface: `@main` (i32 return, 0 argument(s)).
- Global objects used by the test: `@a`, `@b`, `@c`.
- Memory modelling centers on 2 load(s), 3 store(s), 1 alloca(s).
- Relevant IR attributes/flags include `nounwind`, `nsw`, `uwtable`.

## Control Flow
- The function body is split across 6 labelled IR blocks; notable labels include `entry`, `while.cond`, `while.body`, `while.body3`, `while.end`, `while.end4`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=function`, `-passes=polly<no-default-opts;opt-isl>,polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts;opt-isl>,polly<no-default-opts>' -S < %s | FileCheck %s` | `opt %loadNPMPolly '-passes=function(polly<no-default-opts;opt-isl>),function(polly<no-default-opts>)' -S < %s | FileCheck %s`
- FileCheck coverage: 2 check directive line(s).
- Generated-label checks mention `polly.start`.
