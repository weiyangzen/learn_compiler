# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vbuffer_mtbuf.s

Source group: `group-006816-08288b9e207c`
Grouped report: `Docs/researches/groups/group-006816-08288b9e207c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vbuffer_mtbuf.s`
- Purpose: large mixed positive/negative test matrix for GFX12 MTBUF/TBUFFER formatted loads and stores, covering both `d16` and non-`d16` variants across `x/xy/xyz/xyzw` widths.
- Important symbols/configuration: exercises `tbuffer_load_*` and `tbuffer_store_*` families with `format:` expressed as numeric IDs, `BUF_FMT_*`, or `[BUF_DATA_FORMAT_*, BUF_NUM_FORMAT_*]`; addressing modes `off`, `offen`, `idxen`, `idxen offen`; scalar resource operands like `s[8:11]`, `s[12:15]`, `ttmp[4:7]`; soffsets from SGPRs and special registers; maximum `offset:8388607`; and memory behavior bits `th:TH_*` plus `scope:SCOPE_*`.
- Dependencies/integration role: depends on the AMDGPU asm parser/encoder, format-enum tables, resource-descriptor operand validation, and FileCheck diagnostics. It is especially binary-tooling-relevant because it fixes the 12-byte instruction encodings for MTBUF packets and the legal operand space.
- Risks/study notes: negative coverage is as important as positive coverage here: `0` as an invalid scalar offset/resource operand, illegal `glc/slc/dlc` modifiers, and explicitly unsupported removed formats are expected failures. Study the pattern that format ID, cache/scope bits, and addressing-mode bits move through the later encoding bytes; the test is effectively a compressed spec for GFX12 MTBUF encoding.
