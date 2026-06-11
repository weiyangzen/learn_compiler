# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vdsdir_alias.s

Source group: `group-006858-fce6a51916c0`
Grouped report: `Docs/researches/groups/group-006858-fce6a51916c0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vdsdir_alias.s`
Purpose: alias coverage for the direct LDS-load family, confirming older or alternate `lds_*` spellings map onto canonical `ds_*` mnemonics.

- Important aliases are `lds_direct_load -> ds_direct_load` and `lds_param_load -> ds_param_load`.
- Dependencies are the same MC alias/canonical-printing tables as the non-alias direct-load test.
- Integration role: preserves source compatibility for assembly authors while ensuring disassembly normalizes to the `ds_*` namespace.
- Risks: only the default/no-modifier forms are tested, so alias handling for wait modifiers or wider attribute selections is not covered here.
- Study notes: the output demonstrates that canonical printing is strict: even when the source uses `lds_*`, LLVM emits `ds_*` in disassembly.
