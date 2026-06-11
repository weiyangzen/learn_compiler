# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-jump-instructions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-jump-instructions.s`
- Purpose: checks microMIPS jump/call encodings and their delay-slot handling across endianness.
- Important symbols/config: tests `j`, `jal`, `jalr`, `jr`, `jalx`, `jals`, `jalrs`, and aliasing like `j $7` -> `jr $7`, with explicit `nop` encodings after branches/calls.
- Integration/risk/study notes: combines opcode selection with assembler alias expansion and delay-slot emission size differences (`nop` appears as 16-bit or 32-bit depending on form).
