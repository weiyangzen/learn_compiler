# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_in_non_affine.ll
## Purpose
checks invariant-load hoisting inside non-affine subregions. The file comments add: void foo(float A[], float B[], long *p) {
Additional source notes captured from the test comments:
- for (long i = 0; i < 1024; i++)
- for (long j = 0; j < 1024; j++)
- if (B[i])
- A[i * (*p) + j] += i * j;

## Important APIs/Data Structures
- IR entry points: `@foo(ptr %A, ptr %B, ptr %p)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic.
- Operation counts in the source IR: 4 loads, 1 stores, 0 calls, 2 phi nodes, and 10 branches.

## Control Flow
The function-level CFG uses labels `bb`, `bb2`, `bb3`, `bb4`, `bb5`, `bb8`, `bb17`, `bb18`, `bb20`, `bb21`, `bb23`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<detect>`, `-polly-print-detect`, `-disable-output`, `-polly-invariant-load-hoisting=true`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Valid Region for Scop`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
