# Research: sources/llvm-project/polly/test/CodeGen/perf_monitoring_trip_counts_per_scop.ll

## Purpose
- checks generated performance monitoring for per-SCoP trip counts The local comments add context: void f(long A[], long N) { long i; if (true).

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)), `@g` (void return, 2 argument(s)).
- Memory modelling centers on 2 load(s), 4 store(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `nounwind`, `nsw`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `entry`, `next`, `for.i`, `return`, `entry`, `next`, `for.i`, `return`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 6 branch instruction(s), including 4 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-codegen-perf-monitoring`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Performance-monitoring mode integrates generated timers/counters with the SCoP entry and exit paths.

## Risks
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-codegen-perf-monitoring -S < %s | FileCheck %s`
- FileCheck coverage: 8 check directive line(s).
- Generated-label checks mention `polly.merge_new_and_old_trip_count`.
