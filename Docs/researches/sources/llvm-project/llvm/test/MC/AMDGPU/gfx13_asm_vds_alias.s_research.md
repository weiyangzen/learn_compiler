# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vds_alias.s

Source group: `group-006858-fce6a51916c0`
Grouped report: `Docs/researches/groups/group-006858-fce6a51916c0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vds_alias.s`
Purpose: focused alias test for GFX13 VDS mnemonics, verifying that alternate spellings assemble to the same encodings and disassemble back to the canonical names LLVM prefers.

- Configuration is simpler than the main VDS file: `llvm-mc -triple=amdgcn -mcpu=gfx1310 -show-encoding`, plus round-trip through `%extract-encodings`.
- Important aliases covered are `ds_read_* -> ds_load_*`, `ds_write_* -> ds_store_*`, `ds_max_f* -> ds_max_num_f*`, `ds_min_f* -> ds_min_num_f*`, `ds_wrxchg* -> ds_storexchg*`, and shorthand transpose loads like `ds_load_tr_b64 -> ds_load_tr8_b64` and `ds_load_tr_b128 -> ds_load_tr16_b128`.
- Dependencies are the assembler/disassembler alias tables and canonical printer behavior in AMDGPU MC.
- Integration role: this file protects user-facing assembly compatibility while keeping a single canonical spelling in disassembly output. It matters when renaming mnemonics or adjusting parser synonyms.
- Risks: alias tests are intentionally narrow and mostly use simple register numbers, so they validate name mapping more than full operand legality. A future backend could preserve aliases incorrectly in printing or break only offseted forms without this file noticing.
- Study notes: the check lines make LLVM’s preferred canonical namespace explicit; when reading AMDGPU MC tests, alias files are usually the quickest way to identify deprecated or compatibility spellings.
