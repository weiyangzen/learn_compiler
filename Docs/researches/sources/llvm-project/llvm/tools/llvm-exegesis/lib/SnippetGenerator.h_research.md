# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetGenerator.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetGenerator.h`
- Purpose: declares the abstract snippet-generation API and shared helpers.
- Important symbols: `SnippetGenerator`, nested `Options { MaxConfigsPerOpcode }`, `SnippetGeneratorFailure`, and free helpers like `randomBit`, `getFirstCommonBit`, `setRandomAliasing`, `randomizeUnsetVariables`, `validateGeneratedInstruction`.
- Dependencies: depends on benchmark/code-template abstractions plus LLVM MC and error types.
- Integration role: central extension point for benchmark modes and targets; subclasses implement `generateCodeTemplates()`.
- Study notes: the split between template generation and configuration expansion is deliberate: subclasses decide dependency structure, base class handles materialization into `BenchmarkCode`.
