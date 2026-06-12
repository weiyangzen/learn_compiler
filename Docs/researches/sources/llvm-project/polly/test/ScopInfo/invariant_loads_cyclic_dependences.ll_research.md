# Research: sources/llvm-project/polly/test/ScopInfo/invariant_loads_cyclic_dependences.ll
## Purpose
checks cycle handling among invariant-load candidates and dependent statements. The file comments add: Negative test. If we assume UB[*V] to be invariant we get a cyclic
Additional source notes captured from the test comments:
- dependence in the invariant loads that needs to be resolved by
- ignoring the actual accessed address and focusing on the fact
- that the access happened. However, at the moment we assume UB[*V]
- not to be loop invariant, thus reject this region.

## Important APIs/Data Structures
- IR entry points: `@f(ptr noalias %V, ptr noalias %UB, ptr noalias %A)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, noalias inputs.
- Operation counts in the source IR: 6 loads, 1 stores, 0 calls, 2 phi nodes, and 7 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `do.body`, `do.cond`, `do.end`, `for.inc`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-detect`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Statements`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
