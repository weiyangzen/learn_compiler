# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_base_pointer_conditional_2.ll

## Purpose
- checks conditional invariant-load preloading when overflow-sensitive address expressions are used The local comments add context: As (p + q) can overflow we have to check that we load from I[p + q] only if it does not. IRA:      polly.preload.merge:.

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 5 argument(s)).
- Memory modelling centers on 12 load(s), 3 store(s), 4 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- It uses 3 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 1 conditional branch(es).
- Calls in the flow include `@llvm.sadd.with.overflow.i64`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-disable-output`, `-passes=polly-custom<scops>'`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`, `-polly-overflow-tracking=always`, `-polly-print-scops`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- SCoP detection/printing: the file checks Polly's model before or alongside final IR generation.
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- Preload generation: `polly.preload.*` blocks are part of the expected generated CFG.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Pointer-valued SCEVs and base-pointer loads are sensitive to element type, address space, and byte-offset canonicalization.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -polly-invariant-load-hoisting=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s` | `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true < %s | FileCheck %s --check-prefix=IR` | `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true --polly-overflow-tracking=always < %s | FileCheck %s --check-prefix=IRA`
- FileCheck coverage: 37 check directive line(s) with explicit prefix group(s) `IR`, `IRA`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
