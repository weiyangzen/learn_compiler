# Research: sources/llvm-project/polly/test/CodeGen/invariant_cannot_handle_void.ll

## Purpose
- checks invariant-load modelling for awkward byte offsets that cannot be represented through the original element type The local comments add context: The offset of the %tmp1 load wrt. to %buff (62 bytes) is not divisible by the type size (i32 = 4 bytes), thus we will have to represent %buff with a smaller type. In this case i16 is sufficient to represent the.

## Important APIs/Data Structures
- Defined API surface: `@sudecrypt` (void return, 1 argument(s)).
- Memory modelling centers on 7 load(s), 1 store(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `uwtable`.
- Metadata-sensitive pieces include `!llvm.ident`, `!tbaa`.

## Control Flow
- The function body is split across 10 labelled IR blocks; notable labels include `entry`, `if.end`, `if.then.5`, `if.end.6`, `switch.early.test`, `if.then.13`, `if.end.16`, `if.then.19`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 4 conditional branch(es).
- The IR includes 1 switch instruction(s), so generated code must preserve multi-way non-affine control.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-disable-output`, `-passes=polly-custom<scops>'`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`, `-polly-print-scops`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- SCoP detection/printing: the file checks Polly's model before or alongside final IR generation.
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- Preload generation: `polly.preload.*` blocks are part of the expected generated CFG.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -polly-invariant-load-hoisting=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s --check-prefix=SCOP` | `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true %s | FileCheck %s`
- FileCheck coverage: 4 check directive line(s) with explicit prefix group(s) `SCOP`.
- Generated-label checks mention `polly.access.buff`, `polly.access.buff.load`, `polly.preload.begin`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
