# Research: sources/llvm-project/polly/test/CodeGen/partial_write_full_write_that_appears_partial.ll

## Purpose
- checks a write that syntactically appears partial but covers the full relevant domain

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 0 argument(s)).
- Named IR data structures: `%S`.
- Memory modelling centers on 2 store(s), 1 getelementptr expression(s), 1 alloca(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`.
- Metadata-sensitive pieces include `!alias.scope`, `!noalias`.

## Control Flow
- The function body is split across 4 labelled IR blocks; notable labels include `entry`, `if.end75`, `if.then81`, `if.end87`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 3 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- Alias-scope/noalias metadata is part of the observable contract.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.
- Partial-write support integrates imported access restrictions with conditional generated stores.

## Risks
- A partial-write domain that is widened, narrowed, or treated as unconditional can introduce incorrect stores.
- Missing or misplaced metadata could alter downstream alias reasoning even when the generated instructions look structurally correct.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 3 check directive line(s).
- Generated-label checks mention `polly.stmt.if.end87.region_exiting`, `polly.stmt.if.then81`.
