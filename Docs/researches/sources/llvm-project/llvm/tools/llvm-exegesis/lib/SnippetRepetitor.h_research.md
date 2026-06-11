# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetRepetitor.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetRepetitor.h`
- Purpose: declares the repetition abstraction used to fill benchmark functions.
- Important symbols: factory `Create`, virtual `getReservedRegs()`, and virtual `Repeat(...) -> FillFunction`.
- Dependencies: couples `BenchmarkResult` repetition modes, `Assembler.h` filler types, LLVM MC instruction types, and `LLVMState`.
- Integration role: isolates measurement-shape policy from snippet generation and execution.
- Study notes: constructor only stores `State`; all behavior is via subclasses created by the factory.
