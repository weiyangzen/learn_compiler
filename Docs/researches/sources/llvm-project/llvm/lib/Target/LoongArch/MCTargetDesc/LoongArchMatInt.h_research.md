# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMatInt.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMatInt.h`
- Purpose: declares the immediate-materialization helper API.
- Important symbols: `LoongArchMatInt::Inst`, `InstSeq`, `generateInstSeq`.
- Dependencies: `SmallVector`.
- Integration role: lightweight interface for consumers that only need opcode/immediate pairs, not full machine instructions.
- Risks: `Inst::Imm` packs two fields for `BSTRINS_D` (`MSB << 32 | LSB`), so consumers must special-case interpretation.
