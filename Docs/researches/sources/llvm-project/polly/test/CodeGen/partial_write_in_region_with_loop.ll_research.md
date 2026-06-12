# Research: sources/llvm-project/polly/test/CodeGen/partial_write_in_region_with_loop.ll

## Purpose
- checks partial writes inside a region that itself contains a loop The local comments add context: This test verifies that partial writes within non-affine loops are code generated correctly. void foo(long A[], float B[], long *x) {.

## Important APIs/Data Structures
- Defined API surface: `@partial_write_in_region_with_loop` (void return, 3 argument(s)).
- Memory modelling centers on 3 load(s), 2 store(s), 3 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb3`, `bb5`, `bb11`, `bb12`, `bb14`.
- It uses 4 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly-custom<import-jscop;codegen>'`, `-polly-allow-nonaffine-loops`, `-polly-import-jscop-postfix=transformed`, `-verify-dom-info`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- The test depends on JScop import and therefore on the transformed schedule/access annotations expected by `polly-custom<import-jscop;codegen>`.

## Integration Points
- JScop import: transformed domains/schedules feed directly into CodeGen checks.
- Partial-write support integrates imported access restrictions with conditional generated stores.

## Risks
- A partial-write domain that is widened, narrowed, or treated as unconditional can introduce incorrect stores.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly-custom<import-jscop;codegen>' -polly-import-jscop-postfix=transformed -verify-dom-info -polly-allow-nonaffine-loops -S < %s | FileCheck %s`
- FileCheck coverage: 28 check directive line(s).
- Generated-label checks mention `polly.Stmt_bb3__TO__bb11_MayWrite2.cond`, `polly.access.B3`, `polly.indvar`, `polly.j.0`, `polly.stmt.bb3`, `polly.stmt.bb5`, `polly.stmt.bb5.Stmt_bb3__TO__bb11_MayWrite2.partial`, `polly.stmt.bb5.cont`.
