# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/SerialSnippetGenerator.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SerialSnippetGenerator.cpp`
- Purpose: generates snippets that force serial execution to expose latency/dependency behavior.
- Important symbols:
  - `getExecutionModes()` classifies an instruction into serializable modes using aliasing, tied regs, memory, or helper instructions.
  - `computeAliasingInstructions()` finds a second instruction that can create dependencies when needed.
  - `appendCodeTemplates()` emits concrete `CodeTemplate`s for each strategy.
  - `generateCodeTemplates()` chooses the first applicable execution class and errors if none work.
- Dependencies: `CodeTemplate`, `MCInstrDescView`, `Target`.
- Integration role: primary generator for latency-style benchmarks.
- Risks:
  - Memory-based serialization is only partially implemented.
  - Helper-instruction search is randomized and capped by `kMaxAliasingInstructions`, so coverage is heuristic.
- Study notes: serial generation prefers “intrinsic” serialization first, then explicit register aliasing, then two-instruction back-to-back forms.
