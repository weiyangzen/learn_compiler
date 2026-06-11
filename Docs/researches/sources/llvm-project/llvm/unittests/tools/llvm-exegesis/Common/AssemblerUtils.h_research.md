# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Common/AssemblerUtils.h

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Common/AssemblerUtils.h`
- Defines `MachineFunctionGeneratorBaseTest`, a reusable fixture for assembling exegesis snippets into executable functions and optionally running them when target arch matches host arch.
- Important symbols: `Check(...)`, `assembleToFunction`, `assembleToStream`, `ExecutableFunction::create`, `BenchmarkKey::RegisterInitialValues`.
- Integration role: common execution-backed test utility for snippet-generation tests. Risks are host/target mismatch causing partial coverage, and dependence on target machine/object emission pipeline rather than pure IR-level logic.
