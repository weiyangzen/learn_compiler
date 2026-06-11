# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vbuffer_mtbuf.s

Source group: `group-006856-06a0f3a9d27d`
Grouped report: `Docs/researches/groups/group-006856-06a0f3a9d27d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vbuffer_mtbuf.s`
Purpose: large regression matrix for GFX13 typed buffer (`MTBUF`) load/store assembly and disassembly.

Important symbols/configuration: covers `tbuffer_load_*` and `tbuffer_store_*` across `format_x/xy/xyz/xyzw`, `d16` and non-`d16` forms, scalar resource bases (`s[8:11]`, `s[12:15]`, `ttmp[4:7]`), scalar offsets (`s3`, `s61`, `m0`, `s101`), vector addressing (`off`, `v1`, `v[1:2]`), address flags (`offen`, `idxen`), large offsets (`8388607`), cache/threading modifiers (`th:*`, `scope:*`), and a wide set of buffer format spellings. The file also checks that numeric `format:N` values disassemble to canonical `BUF_FMT_*` names.

Dependencies/integration role: depends on MTBUF opcode tables, format-enum mappings, resource/register parsers, and modifier bitfield printers. It is effectively a high-density encode/decode coverage table for typed buffer ABI-relevant instruction layouts.

Risks/study notes: this is the easiest file to regress via enum renumbering or canonical printer changes. It validates many positive combinations but not rejected combinations or semantic resource constraints. Pay attention to the printer collapsing `[BUF_DATA_FORMAT_x, BUF_NUM_FORMAT_y]` into `BUF_FMT_*` names; that canonicalization is a recurring theme.
