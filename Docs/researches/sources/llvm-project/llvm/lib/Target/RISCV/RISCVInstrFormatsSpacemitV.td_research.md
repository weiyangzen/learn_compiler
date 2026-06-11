# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsSpacemitV.td

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsSpacemitV.td`
- Purpose: TableGen formats for SPACEMIT custom RVV dot-product instructions.
- Important symbols: custom opcode records `OPMMA` and `OPMMA_SLIDE`, descriptive `VTypeEncode`/`SlideEncode` lists, and format classes `SMTVMADot` and `SMTVMADotSlide`.
- Encoding model: both formats are 32-bit `InstFormatR`-style custom instructions using `OPC_CUSTOM_1`. They encode sign-mixing mode in bits `13-12`; the sliding variant also uses `funct2` in bits `15-14` and truncates `vs1` to `vs1{4-1}` in the encoded field.
- Dependencies: relies on base `RVInst` and opcode definitions from `RISCVInstrFormats.td`, plus vector register classes like `VR`, `VRM2`.
- Integration role: extends the backend’s declarative encoding layer for vendor-specific vector instructions while reusing standard operand naming/constraint machinery. `UseNamedOperandTable` and the tied/early-clobber constraints make these records suitable for asm/disasm and codegen matching.
- Risks: these are nonstandard custom encodings under `CUSTOM_1`, so collisions or downstream tool mismatches are possible if consumers do not share the same custom ISA contract. The partial `vs1` encoding in slide formats is notable and needs matching decode logic.
- Study notes: the `defvar` lists are naming aids for generating families of instructions elsewhere; this file only defines the format skeletons, not the complete instruction set.
