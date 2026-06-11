# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-eva.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-eva.s`
- Purpose: encoding and MCInst coverage for microMIPS EVA instructions.
- Key config: microMIPS + EVA on `mips32r2`, dual endian, `-show-inst`.
- Important symbols: `prefe`, `cachee`, `lle/sce`, endian-aware loads/stores (`swre/swle/lwre/lwle`), EVA byte/halfword/word memory ops (`lbe/lbue/lhe/lhue/lwe/sbe/she/swe`).
- Integration role: validates EVA extension opcode selection and byte ordering.
- Risks/study notes: many mnemonics differ only by endian/load-store flavor, so this file is mainly about correct opcode family mapping.
