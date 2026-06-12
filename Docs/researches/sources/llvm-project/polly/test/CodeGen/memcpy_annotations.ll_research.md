# Research: sources/llvm-project/polly/test/CodeGen/memcpy_annotations.ll

## Purpose
- checks preservation or recreation of memory intrinsic annotations around Polly-generated memcpy code The local comments add context: Verify that @llvm.memcpy does not get a !alias.scope annotation. @llvm.memcpy takes two pointers, it is ambiguous to which the annotation applies.

## Important APIs/Data Structures
- Defined API surface: `@func` (void return, 3 argument(s)).
- External declarations/intrinsics: `@llvm.memcpy.p0.p0.i64`.
- Relevant IR attributes/flags include `noalias`, `nonnull`, `nsw`, `nuw`, `readonly`.
- Metadata-sensitive pieces include `!alias.scope`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `entry`, `for`, `inc`, `exit`, `return`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 1 conditional branch(es).
- Calls in the flow include `@llvm.memcpy`, `@llvm.memcpy.p0.p0.i64`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- It relies on declared LLVM intrinsics or external functions: `@llvm.memcpy.p0.p0.i64`.
- Alias-scope/noalias metadata is part of the observable contract.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.

## Risks
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.
- Missing or misplaced metadata could alter downstream alias reasoning even when the generated instructions look structurally correct.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 3 check directive line(s).
- Generated-label checks mention `polly.start`.
