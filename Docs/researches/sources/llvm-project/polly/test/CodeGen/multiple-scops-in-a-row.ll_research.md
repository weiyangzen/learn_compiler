# Research: sources/llvm-project/polly/test/CodeGen/multiple-scops-in-a-row.ll

## Purpose
- checks code generation for multiple adjacent SCoPs in one function The local comments add context: This test case has two scops in a row. When code generating the first scop, the second scop is invalidated. This test case verifies that we do not crash due to incorrectly assuming the second scop is still valid.

## Important APIs/Data Structures
- Defined API surface: `@hoge` (void return, 1 argument(s)).
- Memory modelling centers on 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`.

## Control Flow
- The function body is split across 10 labelled IR blocks; notable labels include `bb`, `bb1`, `bb3`, `bb4`, `bb6`, `bb7`, `bb8`, `bb9`.
- Control transfers use 8 branch instruction(s), including 3 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- The main risk is semantic drift between the original reduced IR and Polly's generated replacement region.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s | FileCheck %s`
- FileCheck coverage: 2 check directive line(s).
- Generated-label checks mention `polly.start`.
