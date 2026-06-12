# Research: sources/llvm-project/polly/test/CodeGen/partial_write_impossible_restriction.ll

## Purpose
- checks partial-write generation with an impossible restriction domain The local comments add context: The isl scheduler isolates %cond.false into two instances. A partial write access in one of the instances was never executed, which caused problems when querying for its index expression, which.

## Important APIs/Data Structures
- Defined API surface: `@partial_write_impossible_restriction` (void return, 1 argument(s)).
- Memory modelling centers on 7 load(s), 3 store(s), 4 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`, `nsw`, `nuw`.
- Metadata-sensitive pieces include `!alias.scope`, `!noalias`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `entry`, `cond.true.i.i.i.i1007`, `invoke.cont258`, `invoke.cont274`, `for.body344`, `cond.false`, `cond.end`, `if.then.i.i1141.loopexit`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 3 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly-custom<import-jscop;codegen>'`, `-polly-import-jscop-postfix=transformed`, `-polly-stmt-granularity=bb`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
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
- RUN lines: `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<import-jscop;codegen>' -polly-import-jscop-postfix=transformed -S < %s | FileCheck %s`
- FileCheck coverage: 8 check directive line(s).
- Generated-label checks mention `polly.access..pn`, `polly.merge`, `polly.stmt.cond.end`, `polly.stmt.cond.false`.
