# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/MCInstrDescView.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/MCInstrDescView.cpp`
- Purpose: builds richer instruction/operand views over LLVM MC descriptors, with aliasing analysis.
- Important symbols:
  - `Variable` models tied explicit operands.
  - `Operand` unifies explicit and implicit operands, including register alias tracking and memory/immediate classification.
  - `Instruction::create()` expands explicit and implicit operands, assigns variables, computes def/use alias bitvectors, and caches deduplicated bitvectors via `BitVectorCache`.
  - `hasAliasing*` methods answer serialization/parallelization questions.
  - `AliasingConfigurations` enumerates def/use alias possibilities between two instructions.
  - `DumpMCOperand`/`DumpMCInst` are debug helpers.
- Dependencies: `RegisterAliasing`, LLVM MC descriptor/register APIs.
- Integration role: this is the semantic model snippet generators use instead of raw `MCInstrDesc`.
- Risks:
  - Several indices are stored in `uint8_t` optionals, so assumptions about operand/variable counts are capped below 256.
  - `hasMemoryOperands()` only checks explicit register memory operands; truly odd target encodings may need special handling elsewhere.
- Study notes: `Instruction` precomputes several bitvectors (`AllDefRegs`, `NonMemoryRegs`, etc.) specifically to make generation heuristics cheap.
