# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_mtbuf_err.s

Source group: `group-006757-85f0c48b31df`
Grouped report: `Docs/researches/groups/group-006757-85f0c48b31df_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_mtbuf_err.s`
- Purpose: negative MTBUF test ensuring `null` is rejected where a resource descriptor is required.
- Important symbols/config: `tbuffer_load_format_*` and `tbuffer_store_format_*` variants, including `d16` and component widths `x/xy/xyz/xyzw`; all cases use `null` before `s1 offen offset:4095`.
- Dependencies: MTBUF operand matcher and resource descriptor validation in the AMDGPU assembler.
- Integration role: provides a focused regression test for one invalid operand class across the full typed-buffer format family.
- Risks: narrow scope; it only checks `null` rejection and not other MTBUF structural constraints; exact error column tracking is brittle.
- Study notes: because every mnemonic is otherwise well-formed, these cases isolate the requirement that the buffer resource operand must be a real SGPR resource tuple rather than the `null` pseudo-operand.
