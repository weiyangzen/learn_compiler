# Research: sources/llvm-project/polly/test/CodeGen/partial_write_array.ll

## Purpose
- checks conditional code generation for partial array writes imported from a transformed JScop The local comments add context: Partial write of an array access. for (int j = 0; j < n; j += 1) A[0] = 42.0.

## Important APIs/Data Structures
- Defined API surface: `@partial_write_array` (void return, 2 argument(s)).
- Memory modelling centers on 2 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `noalias`, `nonnull`, `nsw`, `nuw`.
- Metadata-sensitive pieces include `!alias.scope`, `!noalias`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `entry`, `for`, `inc`, `exit`, `return`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly-custom<import-jscop;codegen>'`, `-polly-import-jscop-postfix=transformed`.
- Alias-scope/noalias metadata is part of the observable contract.
- The test depends on JScop import and therefore on the transformed schedule/access annotations expected by `polly-custom<import-jscop;codegen>`.

## Integration Points
- JScop import: transformed domains/schedules feed directly into CodeGen checks.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.
- Partial-write support integrates imported access restrictions with conditional generated stores.

## Risks
- A partial-write domain that is widened, narrowed, or treated as unconditional can introduce incorrect stores.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.
- Missing or misplaced metadata could alter downstream alias reasoning even when the generated instructions look structurally correct.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly-custom<import-jscop;codegen>' -polly-import-jscop-postfix=transformed -S < %s | FileCheck %s`
- FileCheck coverage: 9 check directive line(s).
- Generated-label checks mention `polly.Stmt_body_Write0.cond`, `polly.access.A`, `polly.indvar`, `polly.stmt.body`, `polly.stmt.body.Stmt_body_Write0.partial`, `polly.stmt.body.cont`.
