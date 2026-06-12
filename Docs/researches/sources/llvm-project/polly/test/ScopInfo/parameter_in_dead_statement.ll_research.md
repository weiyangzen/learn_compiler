# Research: sources/llvm-project/polly/test/ScopInfo/parameter_in_dead_statement.ll
## Purpose
Validates Polly ScopInfo behavior for call/mod-ref interaction inside or near the SCoP, parameter extraction and affine expression printing in `@_ZN8NWindows16NSynchronization14CSemaphoreWFMO7ReleaseEi`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Verify we do not create assumptions based on the parameter p_1 which is the load %0 and due to error-assumptions not "part of the SCoP". IR: polly.start

## Important APIs/Data Structures
- Defined IR function(s): `@_ZN8NWindows16NSynchronization14CSemaphoreWFMO7ReleaseEi(i32 %releaseCount)`.
- Declared callable dependency/dependencies: `@_ZN8NWindows16NSynchronization8CSynchro5EnterEv`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `entry.split`.
- Instruction mix relevant to ScopInfo: 1 phi, 0 getelementptr, 4 load, 0 store, 1 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Invalid Context:`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- External declarations/intrinsics: `@_ZN8NWindows16NSynchronization8CSynchro5EnterEv`.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-invariant-load-hoisting=true`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@_ZN8NWindows16NSynchronization14CSemaphoreWFMO7ReleaseEi`.
- A secondary `polly<no-default-opts>` run acts as an integration smoke test for the broader Polly pipeline.

## Risks
- Calls inside/around the region can change assumed alias/mod-ref behavior and invalid context constraints.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s` | `RUN: opt %loadNPMPolly '-passes=polly<no-default-opts>' -S -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s --check-prefix=IR`.
- There are 2 FileCheck directive lines. Representative expectations: `Invalid Context:`; `[releaseCount, p_1] -> {  : releaseCount > 0 }`.
