# Research: sources/llvm-project/polly/include/polly/Pass/PhaseManager.h

## Purpose

`Pass/PhaseManager.h` declares Polly's internal phase sequencer for the new pass manager. It is not itself an LLVM pass; it defines ordered Polly phases and options used by `PollyFunctionPass` and `PollyModulePass`.

## Important APIs and Data Structures

- `enum class PassPhase` lists the ordered pipeline from `Prepare` and `Detection` through optimization, AST generation, and code generation.
- `getPhaseName`, `parsePhase`, and `dependsOnDependenceInfo` support option parsing and dependency checks.
- `PollyPassOptions` stores enabled phases in an `llvm::Bitset`, plus `ViewAll`, `ViewFilter`, and `PrintDepsAnalysisLevel`.
- `enableEnd2End`, `enableDefaultOpts`, `disableAfter`, and `checkConsistency` configure coherent phase sets.
- `bool runPollyPass(Function &F, FunctionAnalysisManager &FAM, PollyPassOptions Opts)` is the execution entry point.

## Control Flow

Callers construct `PollyPassOptions`, enable a phase set, validate consistency, and call `runPollyPass` on a function. The phase order is encoded by the enum, so disabling after a phase truncates execution. Phases that require dependence information can be discovered with `dependsOnDependenceInfo`.

## Dependencies

The header depends on `DependenceInfo.h`, `llvm/ADT/Bitset.h`, and `llvm/IR/PassManager.h`. It specializes `llvm::enum_iteration_traits<polly::PassPhase>` so LLVM enum iteration works over the phase range.

## Integration Points

This is the coordinating layer for detection, printing, graphing, SCoP info, flattening, dependences, JSON import/export, simplification, op-tree forwarding, DeLICM, DCE, maximal static expansion, pruning, optimization, AST generation, and code generation.

## Risks

Consistency is critical: enabling a later phase without prerequisites can produce missing analyses or invalid SCoP state. Phase ordering encodes semantic dependencies, so inserting phases requires careful dependency updates. The bitset indexing assumes `PassPhaseFirst` and `PassPhaseLast` are correct and contiguous over executable phases.

## Test and Build Signals

Tests should cover phase-name parsing, `disableAfter`, default/end-to-end options, consistency errors, and pipelines that require dependence info. Build failures may occur if the enum range or LLVM bitset/enum-iteration APIs change.
