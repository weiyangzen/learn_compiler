# Research: sources/llvm-project/polly/test/ScopInfo/long-compile-time-alias-analysis.ll
## Purpose
guards compile-time behavior of alias analysis and runtime-check construction on many accesses. The file comments add: Verify that the compilation of this test case does not take infinite time.
Additional source notes captured from the test comments:
- At some point Polly tried to model this test case and got stuck in
- computing a lexicographic minima. Today it should gracefully bail out.

## Important APIs/Data Structures
- IR entry points: `@_Z1fR1SS0_Ph(ptr nocapture readonly dereferenceable(56)`.
- Declared/called helpers: `llvm.trap`, `llvm.sadd.with.overflow.i32`.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, integer casts, selects, unreachable/error paths, dereferenceability attributes, readonly/readnone calls.
- Operation counts in the source IR: 27 loads, 2 stores, 5 calls, 18 phi nodes, and 13 branches.

## Control Flow
The function-level CFG uses labels `bb`, `bb18`, `bb37`, `bb51`, `bb52`, `bb57`, `bb74`, `bb104`, `bb105`, `bb109`, `bb120`, `bb124`, `bb145`, `bb173`, `... 1 more`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. Error or unreachable-style blocks are intentionally present and must not create bogus dependences or invalid schedules. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.

## Risks
- This file is partly a scalability guard; seemingly harmless algorithmic changes can reintroduce long compile times.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`
- No FileCheck expectations were found; validation is likely by command success/failure only.
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
