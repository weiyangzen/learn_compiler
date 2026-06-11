# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-basic-a64-instructions.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-basic-a64-instructions.s`
- Purpose: spot-check encoding of CRC extension instructions.
- Important symbols/configuration: `RUN` enables `-mattr=+crc`; covers `crc32*` and `crc32c*` byte/halfword/word/xword variants.
- Dependencies/integration role: guards feature-gated instruction availability and opcode fields for CRC32 instructions in the base A64 ISA extension set.
- Risks: narrow scope; only positive encoding cases, no diagnostic coverage here.
- Study notes: quickest file to confirm operand width conventions, especially that `crc32x/crc32cx` consume an X source but still write W destinations.
