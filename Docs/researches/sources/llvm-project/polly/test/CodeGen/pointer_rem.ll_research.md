# Research: sources/llvm-project/polly/test/CodeGen/pointer_rem.ll

## Purpose
- checks pointer remainder/modulo expression handling in generated code The local comments add context: This test is to ensure that for we generate signed remainder for the polly.cond check. AST: isl ast :: foo1.

## Important APIs/Data Structures
- Defined API surface: `@foo1` (void return, 2 argument(s)).
- Named IR data structures: `%struct.A`.
- Memory modelling centers on 1 load(s), 1 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `nsw`, `readnone`.

## Control Flow
- The function body is split across 6 labelled IR blocks; notable labels include `entry`, `entry.split`, `for.body.preheader`, `for.cond.cleanup.loopexit`, `for.cond.cleanup`, `for.body`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-disable-output`, `-passes=polly-custom<ast>'`, `-passes=polly-custom<codegen>'`, `-polly-print-ast`, `-polly-print-scops`, `-polly-process-unprofitable`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- SCoP detection/printing: the file checks Polly's model before or alongside final IR generation.

## Risks
- Pointer-valued SCEVs and base-pointer loads are sensitive to element type, address space, and byte-offset canonicalization.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -polly-process-unprofitable '-passes=polly-custom<ast>' -polly-print-scops -polly-print-ast -disable-output -S < %s | FileCheck %s --check-prefix=AST` | `opt %loadNPMPolly -polly-process-unprofitable '-passes=polly-custom<codegen>' -polly-print-scops -S < %s | FileCheck %s --check-prefix=CODEGEN`
- FileCheck coverage: 3 check directive line(s) with explicit prefix group(s) `AST`, `CODEGEN`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
