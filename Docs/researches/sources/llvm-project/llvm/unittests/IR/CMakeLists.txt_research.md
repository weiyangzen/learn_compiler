# Research: sources/llvm-project/llvm/unittests/IR/CMakeLists.txt

Source group: `group-007245-c18cda641393`
Grouped report: `Docs/researches/groups/group-007245-c18cda641393_research.md`

## `sources/llvm-project/llvm/unittests/IR/CMakeLists.txt`
- Purpose: defines the `IRTests` unittest target and its LLVM component dependencies.
- Important configuration: links `Analysis`, `AsmParser`, `Core`, `Support`, `Passes`, `TargetParser`, `TransformUtils`, `ScalarOpts`; sources include a wide span of IR unit tests plus `CFGBuilder.cpp` and `CoreBindings.cpp`.
- Dependencies: `LLVMTestingSupport` is linked privately in addition to component linkage.
- Integration role: this is the aggregation point for IR-layer unit coverage, including analysis, passes, metadata, verifier, debug info, type system, and C bindings.
- Risks: changes in component linkage can break large portions of the target; the file itself is build wiring, not behavior.
- Study notes: inclusion of `CFGBuilder.cpp` here confirms it is test support code compiled directly into `IRTests`, not a standalone library target.
