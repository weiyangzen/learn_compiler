# Research: sources/llvm-project/polly/test/CodeGen/perf_monitoring.ll

## Purpose
- checks Polly performance-monitoring instrumentation in generated code The local comments add context: void f(long A[], long N) { long i; if (true).

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)).
- Memory modelling centers on 5 load(s), 5 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `nounwind`, `nsw`.

## Control Flow
- The function body is split across 4 labelled IR blocks; notable labels include `entry`, `next`, `for.i`, `return`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 3 branch instruction(s), including 2 conditional branch(es).
- Calls in the flow include `@atexit`, `@fflush`, `@llvm.x86.rdtscp`, `@printf`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-codegen-perf-monitoring`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Region replacement: checks mention `polly.split_new_and_old`, the join between original and generated control flow.
- Performance-monitoring mode integrates generated timers/counters with the SCoP entry and exit paths.

## Risks
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-codegen-perf-monitoring -S < %s | FileCheck %s`
- FileCheck coverage: 45 check directive line(s).
- Generated-label checks mention `polly.merge_new_and_old`, `polly.split_new_and_old`.
