# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mtbuf.s

Source group: `group-006766-ac4ed9b1da75`
Grouped report: `Docs/researches/groups/group-006766-ac4ed9b1da75_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mtbuf.s`
- Combined positive and negative MTBUF test for GFX11. One `RUN` line checks encodings with `-show-encoding`; the second checks diagnostics for the trailing “Removed formats” cases using `-filetype=null` and `GFX11-ERR`.
- Main instruction families are `tbuffer_load_*` and `tbuffer_store_*`, with both normal and `d16` forms across `x`, `xy`, `xyz`, and `xyzw` variants. The file is effectively a format/operand matrix for MTBUF.
- Important symbols/configuration: format spelling is tested in both compact form (`BUF_FMT_*`) and split form (`[BUF_DATA_FORMAT_*, BUF_NUM_FORMAT_*]`). Addressing/modifier coverage includes `off`, VGPR offsets, `offen`, `idxen`, combined `idxen offen`, literal/SGPR offset sources (`s3`, `s101`, `m0`, immediates), `ttmp` resources, `offset:4095`, and cache flags `glc/slc/dlc`.
- Dependencies are LLVM AMDGPU format tables, parser aliasing between compact and split format syntax, operand encoding rules for scalar/vector address sources, and exact opcode/bitfield encodings for `gfx1100`.
- Integration role: high-value binary compatibility test for MTBUF encoding tables. It also documents GFX11 ISA deltas by asserting some GFX10-era formats now produce `unsupported format`.
- Risks: this is a large cross-product file, so small ISA-table changes can trigger many failures. The negative tail is especially important because it encodes a feature-removal contract, but it is also where naming/table drift is most likely.
- Study note: the structure makes it easy to map format numbers `1..63` to named `BUF_FMT_*` entries and to see which operands affect only modifier bits versus which switch the opcode family.
