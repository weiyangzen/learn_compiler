# Research: sources/llvm-project/polly/test/CodeGen/loop_with_condition_2.ll

## Purpose
- checks loop code generation where conditional branches restrict statement execution The local comments add context: Verify that we actually detect this loop as the innermost loop even though there is a conditional inside.

## Important APIs/Data Structures
- Defined API surface: `@loop_with_condition` (void return, 1 argument(s)), `@main` (i32 return, 0 argument(s)).
- External declarations/intrinsics: `@llvm.memset.p0.i64`.
- Global objects used by the test: `@A`, `@B`.
- Memory modelling centers on 3 load(s), 3 store(s), 4 getelementptr expression(s).
- Relevant IR attributes/flags include `nounwind`.

## Control Flow
- The function body is split across 27 labelled IR blocks; notable labels include `entry`, `for.cond`, `for.body`, `if.then`, `if.else`, `if.end`, `for.inc`, `for.end`.
- It uses 4 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 25 branch instruction(s), including 9 conditional branch(es).
- Calls in the flow include `@llvm.memset.p0.i64`, `@loop_with_condition`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-aa-pipeline=basic-aa`, `-disable-output`, `-passes=polly-custom<ast>'`, `-polly-ast-detect-parallel`, `-polly-print-ast`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@llvm.memset.p0.i64`.

## Integration Points
- The file integrates with LLVM lit by piping this IR through Polly and matching the generated LLVM IR or diagnostic SCoP dump.

## Risks
- The main risk is semantic drift between the original reduced IR and Polly's generated replacement region.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<ast>' -polly-print-ast -polly-ast-detect-parallel -disable-output < %s | FileCheck %s`
- FileCheck coverage: 8 check directive line(s).
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
