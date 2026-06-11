# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1d.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1d.s`
Positive encoding/disassembly test for SME `st1d` horizontal and vertical tile stores, including brace and alias forms. Key configuration is the standard LLVM MC round-trip matrix: encode under `+sme`, reject without SME, disassemble known encodings, and confirm `<unknown>` under `-sme`; operands show the legal address form `[xN, xM, lsl #3]` or `[sp]`. Study note: this file effectively documents the bit-pattern split between `za?h.d` and `za?v.d` while also pinning alias normalization to braced syntax.
