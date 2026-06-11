# Research: sources/llvm-project/llvm/lib/Transforms/Utils/Evaluator.cpp

Source group: `group-006689-a5f6712949f7`
Grouped report: `Docs/researches/groups/group-006689-a5f6712949f7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/Evaluator.cpp`
- Purpose: implements an LLVM IR interpreter-style constant evaluator used to execute simple, side-effect-constrained functions and blocks at compile time.
- Important symbols: `isSimpleEnoughValueToCommit*` filters storeable constants to backend-safe forms; `Evaluator::MutableValue`/`MutableAggregate` model mutable global memory snapshots; `ComputeLoadResult` resolves loads from mutated or initializer-backed globals; `EvaluateBlock` is the main instruction evaluator; `EvaluateFunction` executes whole functions with recursion/loop rejection.
- Dependencies/configuration: heavily relies on `DataLayout`, `ConstantFoldConstant`, `ConstantFoldInstOperands`, `ConstantFoldCall`, `ConstantFoldLoadFromConst`, plus IR classes for globals, intrinsics, branches, and aliases. `DEBUG_TYPE` is `evaluator`.
- Integration role: supports transforms needing semantic evaluation of LLVM IR without full codegen/runtime execution, tracking mutated globals, pseudo-allocas as temporary globals, call folding, and limited intrinsic handling.
- Risks/limits: rejects volatile ops, array allocas, varargs, interposable callees, unresolved function pointers, unsupported intrinsics/terminators, recursion, loops, large/non-noop `memset`, and complex stored constants. Pointer-cast stripping is tracked because return values derived that way may be unsafe to expose.
- Study notes: memory modeling is “initializer + mutation overlay” keyed by `GlobalVariable*`; control flow only succeeds for single-pass CFG traversal; PHIs are evaluated on block transitions; some intrinsics are ignored (`lifetime`, `assume`, `sideeffect`, `pseudoprobe`) while `invariant_start` populates `Invariants`.
