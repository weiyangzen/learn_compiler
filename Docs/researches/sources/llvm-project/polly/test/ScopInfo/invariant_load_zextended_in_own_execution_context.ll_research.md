# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_zextended_in_own_execution_context.ll
## Purpose
ensures a zero-extended invariant value is constrained in the execution context where it is materialized. The file comments add: Function Attrs: uwtable

## Important APIs/Data Structures
- IR entry points: `@_Z13dotableswitchP9Classfile()`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: conditional branches, loads, stores.
- Operation counts in the source IR: 3 loads, 1 stores, 0 calls, 0 phi nodes, and 4 branches.

## Control Flow
The function-level CFG uses labels `entry`, `while.body`, `while.end`, `for.body`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`, `-passes=polly<no-default-opts>`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: execution context constraints are checked, SCoP parameter context is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -disable-output < %s`
- Representative CHECK expectations:
  - `Execution Context: [p_0_loaded_from_currpc] -> {  :  }`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
