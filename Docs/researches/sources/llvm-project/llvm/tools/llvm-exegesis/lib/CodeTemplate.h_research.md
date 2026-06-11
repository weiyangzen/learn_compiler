# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/CodeTemplate.h

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/CodeTemplate.h`
- Purpose: declares instruction and snippet template structures plus execution-mode taxonomy.
- Important symbols:
  - `InstructionTemplate` exposes `getValueFor()` by `Variable` or `Operand`.
  - `ExecutionMode` enumerates why an instruction is serial/parallel and is used as a bitmask.
  - `CodeTemplate` holds execution classification, config/info strings, instruction list, and optional scratch-memory register.
- Dependencies: `MCInstrDescView`, LLVM `BitmaskEnum`.
- Integration role: shared contract between instruction analysis and snippet generation.
- Study notes: `CodeTemplate::Config` is user-visible metadata later carried into `BenchmarkKey`.
