# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetGenerator.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetGenerator.cpp`
- Purpose: shared machinery for turning instruction templates into runnable benchmark configurations, including register forbidding, operand randomization, and initial register setup inference.
- Important symbols: `SnippetGenerator::generateConfigurations()`, `computeRegisterInitialValues()`, `generateSelfAliasingCodeTemplates()`, `generateUnconstrainedCodeTemplates()`, `randomGenerator()`, `randomizeUnsetVariables()`, and `validateGeneratedInstruction()`.
- Dependencies: relies on `LLVMState`, `InstructionTemplate`, `CodeTemplate`, `RegisterAliasing`, `ExegesisTarget`, and LLVM MC operand/type metadata.
- Integration role: base implementation used by target-specific serial/parallel generators; it converts abstract templates into concrete `BenchmarkCode` objects and enforces scratch-memory constraints for memory ops.
- Risks: randomness is process-global and only weakly testable; immediate randomization is mostly stubbed to constant `1`; target-specific operand handling is delegated and becomes a hard error if unsupported.
- Study notes: `computeRegisterInitialValues()` is intentionally conservative, zero-initializing first uses of registers that were never defined earlier in the snippet.
