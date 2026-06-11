# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/SnippetRepetitorTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/SnippetRepetitorTest.cpp`
- Tests `SnippetRepetitor` expansion into machine basic blocks for `Duplicate` and `Loop` modes, including loop-body sizing and live-in registers.
- Important symbols: `SnippetRepetitor::Create`, `FunctionFiller`, `MachineFunction`, `kMinInstructions`, `kLoopBodySize`.
- Integration role: verifies machine-level construction of benchmark repetition scaffolding rather than MC snippet content; ABI-sensitive around chosen loop counter register.
