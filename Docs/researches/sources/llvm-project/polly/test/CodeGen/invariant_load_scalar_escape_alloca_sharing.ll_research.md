# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_scalar_escape_alloca_sharing.ll

## Purpose
- checks scalar escapes and shared alloca storage under invariant-load hoisting The local comments add context: Verify the preloaded %tmp0 is stored and communicated in the same alloca. In this case, we do not reload %ncol.load from the scalar stack slot, but instead use directly the preloaded value stored in GlobalMap.

## Important APIs/Data Structures
- Defined API surface: `@melt_data` (void return, 2 argument(s)).
- Global objects used by the test: `@ncol`.
- Memory modelling centers on 9 load(s), 2 store(s), 4 getelementptr expression(s), 4 alloca(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `entry`, `entry.split`, `while.body.lr.ph`, `while.body`, `if.then`, `while.cond.backedge`, `while.cond.while.end_crit_edge`, `while.end`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 3 conditional branch(es).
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
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -S < %s | FileCheck %s`
- FileCheck coverage: 5 check directive line(s).
