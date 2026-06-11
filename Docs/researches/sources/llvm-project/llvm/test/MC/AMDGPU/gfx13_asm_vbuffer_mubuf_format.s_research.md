# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vbuffer_mubuf_format.s

Source group: `group-006857-63335311841d`
Grouped report: `Docs/researches/groups/group-006857-63335311841d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vbuffer_mubuf_format.s`
Purpose: focused MC regression test for VBUFFER/MUBUF format instructions on GFX13, especially typed/format load-store encodings and their d16 variants.

- Configuration matches the standard MC pattern: assemble with `llvm-mc` for `amdgcn/gfx1310`, check encodings, then round-trip disassemble through `%extract-encodings`.
- Important symbols are the format instruction families: `buffer_load_format_{x,xy,xyz,xyzw}`, `buffer_store_format_{x,xy,xyz,xyzw}`, `buffer_load_d16_format_*`, `buffer_store_d16_format_*`, and `buffer_*_d16_hi_format_x`.
- The operand matrix mirrors the main file: boundary VGPR tuples, multiple resource SGPR bases, scalar offset sources including `m0`, addressing modifiers `idxen/offen`, explicit `offset:0/7/8388607`, and thread/scope qualifiers for load/store bypass/non-temporal forms.
- Integration role: this isolates typed/format opcode encoding space from the broader raw-byte and atomic tests. It is valuable because format instructions use different opcodes and width semantics than plain `buffer_load_b*`/`buffer_store_b*`.
- Dependencies visible here are again only LLVM MC test infrastructure, but conceptually this file depends on correct AMDGPU typed-buffer parser, encoder, and printer handling.
- Risks: unlike the main file, there is no explicit older-architecture rejection coverage, so feature gating regressions for format ops would need to be caught elsewhere. The repeated matrix also means a missing variant can be easy to overlook unless generated systematically.
- Study notes: compare this file against the main MUBUF test to separate “raw element width” encodings from “format/typed” encodings. The opcode byte changes while many operand-bit positions stay stable, making it useful for learning which bytes encode opcode class versus addressing/control fields.
