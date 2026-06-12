# Research: sources/llvm-project/polly/test/ScopInfo/out-of-scop-use-in-region-entry-phi-node-nonaffine-subregion.ll
## Purpose
Validates Polly ScopInfo behavior for phi/scalar dependency modeling in `@func`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Check whether %newval is identified as escaping value, even though it is used in a phi that is in the region. Non-affine subregion case.

## Important APIs/Data Structures
- Defined IR function(s): `@func()`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `subregion_entry`, `subregion_exit`, `exit`.
- Instruction mix relevant to ScopInfo: 6 phi, 0 getelementptr, 2 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@func`.
- A secondary `polly<no-default-opts>` run acts as an integration smoke test for the broader Polly pipeline.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s 2>&1 | FileCheck %s`.
- There are 13 FileCheck directive lines. Representative expectations: `subregion_entry.region_entering:`; `%loop_carried.ph = phi float [ %newval.merge, %backedge ], [ undef, %entry ]`; `polly.merge_new_and_old:`; `%newval.merge = phi float [ %newval.final_reload, %polly.exiting ], [ %newval, %subregion_exit.region_exiting ]`; `polly.start:`; `store float %loop_carried.ph, ptr %loop_carried.phiops`.
