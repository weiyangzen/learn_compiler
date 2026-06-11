# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vbuffer_mtbuf_alias.s

Source group: `group-006816-08288b9e207c`
Grouped report: `Docs/researches/groups/group-006816-08288b9e207c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vbuffer_mtbuf_alias.s`
- Purpose: alias-printer test for MTBUF `d16` syntax variants.
- Important symbols/configuration: verifies `tbuffer_load_format_d16_{x,xy,xyz,xyzw}` canonicalize to `tbuffer_load_d16_format_*`, and `tbuffer_store_format_d16_*` canonicalize to `tbuffer_store_d16_format_*`, while preserving operands, formats, offsets, and encodings.
- Dependencies/integration role: depends on AMDGPU asm alias tables and canonical printer output, complementing the larger MTBUF encoding file by checking user-visible alternate spellings.
- Risks/study notes: this file is intentionally narrow; it protects compatibility of alternate mnemonics but does not revalidate the whole MTBUF operand matrix. If canonical names change, this file will fail even if encodings remain correct.
