# Research: sources/llvm-project/polly/test/CodeGen/partial_write_in_region.ll

## Purpose
- checks partial writes inside a multi-block region The local comments add context: void foo(long A[], float B[], float C[]) { for (long i = 0; i < 1024; i++) { if (A[i]) {.

## Important APIs/Data Structures
- Defined API surface: `@partial_write_in_region` (void return, 3 argument(s)).
- Memory modelling centers on 3 load(s), 3 store(s), 4 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb5`, `bb9b`, `bb9`, `bb10`, `bb12`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly-custom<import-jscop;codegen>'`, `-polly-import-jscop-postfix=transformed`, `-verify-dom-info`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- The test depends on JScop import and therefore on the transformed schedule/access annotations expected by `polly-custom<import-jscop;codegen>`.

## Integration Points
- JScop import: transformed domains/schedules feed directly into CodeGen checks.
- Partial-write support integrates imported access restrictions with conditional generated stores.

## Risks
- A partial-write domain that is widened, narrowed, or treated as unconditional can introduce incorrect stores.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly-custom<import-jscop;codegen>' -polly-import-jscop-postfix=transformed -verify-dom-info -S < %s | FileCheck %s`
- FileCheck coverage: 14 check directive line(s).
- Generated-label checks mention `polly.Stmt_bb2__TO__bb9_MayWrite2.cond`, `polly.access.B11`, `polly.indvar`, `polly.stmt.bb5`, `polly.stmt.bb5.Stmt_bb2__TO__bb9_MayWrite2.partial`, `polly.stmt.bb5.cont`, `polly.stmt.bb9b`.
