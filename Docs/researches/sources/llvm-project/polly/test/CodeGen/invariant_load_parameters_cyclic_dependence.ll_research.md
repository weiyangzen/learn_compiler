# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_parameters_cyclic_dependence.ll

## Purpose
- checks parameter construction when invariant loads create cyclic-looking dependence between parameters The local comments add context: SCOP:         Assumed Context: SCOP-NEXT:    [p_0, tmp4] -> {  :  } SCOP-NEXT:    Invalid Context:.

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 4 argument(s)).
- Memory modelling centers on 4 load(s), 1 store(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 9 labelled IR blocks; notable labels include `entry`, `for.cond`, `for.body`, `for.cond.1`, `for.body.4`, `for.inc`, `for.end`, `for.inc.8`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 8 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-disable-output`, `-passes=polly-custom<scops>'`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`, `-polly-print-scops`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- SCoP detection/printing: the file checks Polly's model before or alongside final IR generation.
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- Preload generation: `polly.preload.*` blocks are part of the expected generated CFG.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s --check-prefix=SCOP` | `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -S < %s | FileCheck %s`
- FileCheck coverage: 1 check directive line(s) with explicit prefix group(s) `SCOP`.
- Generated-label checks mention `polly.preload.merge`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
