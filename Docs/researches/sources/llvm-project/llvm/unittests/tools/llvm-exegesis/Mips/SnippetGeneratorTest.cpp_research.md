# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Mips/SnippetGeneratorTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Mips/SnippetGeneratorTest.cpp`
- Exercises serial and parallel snippet-template generation on Mips for explicit self-dependencies, forbidden-register exhaustion, and memory operands.
- Important symbols: `SerialSnippetGenerator`, `ParallelSnippetGenerator`, `CodeTemplate`, `InstructionTemplate`, `ExecutionMode`, and deterministic `randomGenerator().seed(0)`.
- Integration role: behavioral contract for exegesis snippet synthesis. Study note: assertions are about template structure and operand classes, not final assembled bytes.
