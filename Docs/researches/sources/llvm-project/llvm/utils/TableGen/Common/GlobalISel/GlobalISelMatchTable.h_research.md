# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTable.h

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTable.h`
- Purpose: core declaration hub for GlobalISel match-table generation. It models emitted table records, matcher trees, predicate/action/renderer objects, and the type abstractions used while lowering TableGen rules into a bytecode-like table interpreted later by `GIMatchTableExecutorImpl.h`.
- Important symbols/configuration: `MatchTableRecord` encodes output formatting plus semantic markers like labels/jump targets; `MatchTable` tracks contents, label indices, current size, coverage mode, and combiner mode; `LLTCodeGen`, `LLTCodeGenOrTempType`, `KnownTypes`, and `TypeIDValues` bridge TableGen-visible types to runtime LLT references; `optimizeRuleset` and matcher subclasses (`GroupMatcher`, `SwitchMatcher`, `RuleMatcher`) define the optimization/emission pipeline.
- Dependencies: heavy dependence on LLVM TableGen and CodeGen types (`Record`, `CodeGenInstruction`, `CodeGenRegisterClass`, `TreePredicateFn`, `LowLevelType`, `MVT`), ADT containers, and runtime-emitted enum/value conventions. Many declarations imply out-of-line implementations elsewhere.
- Integration role: this is the shared IR between pattern parsing/lowering and executor emission. `RuleMatcher` aggregates matched instructions, operand bindings, temp IDs, required features/HwMode, C++ predicates, and actions; renderers/actions then serialize into a `MatchTable` consumed by the generated executor.
- Risks: correctness depends on many stateful invariants not enforced by types alone: `finalize()` before optimized grouped/switch emission, label definition before use, `CurrentSize` matching encoded width, `KnownTypes`/`TypeIDValues` being initialized globally, `NextTempTypeIdx` descending into negative IDs, and `recordsOperand()`/`canHoistOutsideOf()` driving safe predicate motion. Several APIs `llvm_unreachable` on misuse.
- Study notes: read this as a declarative bytecode compiler. First understand `RuleMatcher` ownership/state, then predicate kinds, then renderers/actions, then the two higher-level optimizers (`GroupMatcher`, `SwitchMatcher`).
