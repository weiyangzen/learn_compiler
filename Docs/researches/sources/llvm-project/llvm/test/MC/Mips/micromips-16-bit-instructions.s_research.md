# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-16-bit-instructions.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-16-bit-instructions.s`
- Purpose: encoding test for documented 16-bit microMIPS instruction forms in little- and big-endian modes.
- Key config: dual-endian `llvm-mc -mattr=micromips`; includes auto-inserted nops after some control-flow instructions.
- Important symbols: compressed ALU, loads/stores, stack-pointer immediates, `li16`, `movep`, `jr16`, `beqz16/bnez16`, `b16`, `break16`, `sdbbp16`.
- Integration role: ensures opcode selection and byte order for the 16-bit subset.
- Risks/study notes: some source mnemonics (`b`) canonicalize to `b16`; control-flow encodings include delay-slot/nop behavior in output expectations.
