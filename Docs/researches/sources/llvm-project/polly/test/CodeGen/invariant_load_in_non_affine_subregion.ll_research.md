# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_in_non_affine_subregion.ll

## Purpose
- guards invariant-load hoisting inside a non-affine subregion that previously crashed code generation The local comments add context: This crashed at some point as the invariant load is in a non-affine subregion. Just check it does not anymore.

## Important APIs/Data Structures
- Defined API surface: `@sgffile_add_debuginfo` (void return, 0 argument(s)).
- External declarations/intrinsics: `@dummy`.
- Named IR data structures: `%struct.d`.
- Global objects used by the test: `@board`, `@output_flags`, `@dragon`.
- Memory modelling centers on 4 load(s), 3 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `uwtable`.

## Control Flow
- The function body is split across 13 labelled IR blocks; notable labels include `entry`, `entry.split`, `for.cond1.preheader`, `if.then7`, `sw.bb`, `sw.bb13`, `if.end15`, `land.lhs.true23`.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 11 branch instruction(s), including 5 conditional branch(es).
- The IR includes 1 switch instruction(s), so generated code must preserve multi-way non-affine control.
- Calls in the flow include `@dummy`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@dummy`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- Non-affine region support integrates original branch structure with generated statement and exit handling.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -S < %s | FileCheck %s`
- FileCheck coverage: 1 check directive line(s).
- Generated-label checks mention `polly.start`.
