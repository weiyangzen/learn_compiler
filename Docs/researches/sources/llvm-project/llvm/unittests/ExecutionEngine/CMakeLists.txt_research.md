# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/CMakeLists.txt

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/CMakeLists.txt`
- **Purpose:** Declares the top-level `ExecutionEngineTests` target and adds JITLink/Orc/MCJIT subdirectories.
- **Important symbols/configuration:** Links core execution-engine-related LLVM components; conditionally adds `MCJIT` tests only if native architecture is both built and JIT-enabled using `LLVM_TARGETS_TO_BUILD`, `LLVM_TARGETS_WITH_JIT`, and `LLVM_NATIVE_ARCH`.
- **Dependencies:** Execution engine, interpreter, ORC JIT, runtime dyld, MC, core, support.
- **Integration role:** Build orchestration layer for execution-engine-related unittest suites.
- **Risks:** Conditional MCJIT enablement can hide tests on unsupported builds; this is intentional platform gating.
- **Study notes:** Shows LLVM’s standard way to avoid building native-arch JIT tests when the target backend is unavailable.
