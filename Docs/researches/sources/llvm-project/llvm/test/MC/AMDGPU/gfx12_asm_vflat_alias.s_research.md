# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vflat_alias.s

Source group: `group-006818-8df758974c9c`
Grouped report: `Docs/researches/groups/group-006818-8df758974c9c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vflat_alias.s`
- Purpose: alias test for alternate atomic mnemonics within the flat/global VMEM families.
- Important configuration: same GFX12 `llvm-mc -show-encoding` positive test flow.
- Important symbols: alias spellings `flat_atomic_csub_u32`, `flat_atomic_fmax/fmin`, `flat_atomic_max_f32/min_f32`, and matching `global_atomic_*` aliases. All must canonicalize to `*_sub_clamp_u32` or `*_max_num_f32` / `*_min_num_f32`.
- Dependencies: AMDGPU mnemonic alias handling plus canonical disassembly printer.
- Integration role: preserves compatibility for alternate atomic names while enforcing one canonical printed mnemonic per opcode.
- Risks: alias regressions are easy to miss if only canonical mnemonics are tested elsewhere; printer changes would affect downstream tests and user expectations.
- Study notes: this file complements `gfx12_asm_vflat.s` by checking naming compatibility only; the encodings themselves are already covered in the main VMEM suite.
