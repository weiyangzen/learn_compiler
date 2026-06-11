# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/OrcCAPITest.cpp

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/OrcCAPITest.cpp`
- Purpose: extensive C API integration suite for ORCv2/LLJIT bindings.
- Important symbols/config: `OrcCAPITestBase` owns `LLVMOrcLLJITRef`, `ExecutionSession`, `MainDylib`, builds IR/object test inputs, gates unsupported triples, and synthesizes `sum` IR with target-specific i32 extension attributes. Tests cover symbol-string pooling, JITDylib lookup, absolute-symbol materialization units, raw `ExecutionSessionLookup`, custom definition generators, resource trackers, object buffers, debug support, execution, custom materialization responsibilities, and suspended lookup continuation.
- Dependencies: `llvm-c/*` ORC/LLJIT APIs, core LLVM IR parser/compiler utilities, `ObjectLinkingLayer`, GDB JIT loader interface.
- Integration role: acts as the main ABI-level contract check between C clients and ORC internals, including ownership/retain-release behavior for symbol strings and materialization objects.
- Risks: huge surface area and strong host dependence; many tests must skip on unsupported triples or non-JITLink backends. Manual resource management in callbacks is error-prone by design.
- Study notes: the suspended-lookup test is particularly valuable for understanding async definition generators and `LLVMOrcLookupStateContinueLookup`.
