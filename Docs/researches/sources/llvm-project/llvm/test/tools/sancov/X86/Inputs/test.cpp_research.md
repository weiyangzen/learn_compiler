# Research: sources/llvm-project/llvm/test/tools/sancov/X86/Inputs/test.cpp

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/sancov/X86/Inputs/test.cpp`
Purpose: main sancov X86 input used to generate `.sancov` coverage artifacts. Important symbols: external `foo`, non-inlined `bar(std::string)`, and `main` with argc-controlled branch to `foo`, unconditional `bar("str")`, and `printf("main\n")`. Integration role: creates predictable differential coverage sets between two executions. Risk/study note: comments document the exact build/run recipe, which is part of the test provenance.
