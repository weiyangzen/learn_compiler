# Research: sources/llvm-project/llvm/test/MC/Mips/dsp/valid.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/dsp/valid.s`
Positive encoding coverage for a broad slice of DSP instructions under `-mattr=dsp`, using `llvm-mc -show-encoding | FileCheck`. Important symbols are the instruction spellings and dual forms such as accumulator/non-accumulator `madd/msub`, `mfhi/mflo`, `mthi/mtlo`, plus boundary examples like `extp 31`, `shilo 16`, and `wrdsp $5, 31` canonicalizing to the maskless spelling. Integration role is regression coverage for mnemonic parsing, operand forms, canonical printing, and exact byte encodings; risk is incomplete semantic coverage because this only checks assembled bytes, not execution or disassembly round-trip.
