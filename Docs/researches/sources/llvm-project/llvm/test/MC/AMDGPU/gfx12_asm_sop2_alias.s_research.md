# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_sop2_alias.s

Source group: `group-006815-132b9f3dade8`
Grouped report: `Docs/researches/groups/group-006815-132b9f3dade8_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_sop2_alias.s`
Purpose: alias-parsing regression test for a small set of GFX12 `SOP2` spellings that should assemble to newer/canonical mnemonics. It ensures user-facing legacy or shorthand assembly syntax remains accepted while encoding as the backend’s preferred opcode names.

Important symbols/configuration: one `RUN:` line assembles with `llvm-mc -mcpu=gfx1200` and checks output with a single `GFX12` prefix. The aliases shown are explicit: `s_add_i32 -> s_add_co_i32`, `s_add_u32 -> s_add_co_u32`, `s_add_u64 -> s_add_nc_u64`, `s_addc_u32 -> s_add_co_ci_u32`, `s_sub_i32 -> s_sub_co_i32`, `s_sub_u32 -> s_sub_co_u32`, `s_sub_u64 -> s_sub_nc_u64`, `s_subb_u32 -> s_sub_co_ci_u32`, and FP min/max aliases mapping to `*_num_*` forms.

Dependencies: `llvm-mc` and `FileCheck`; comments note this file is also auto-generated, here with `--unique --sort --version 6`, so the alias list is normalized and deduplicated.

Integration role: this file complements the main encoding test by locking down parser compatibility and canonical pretty-print behavior. It is important for assembler users, test stability, and any tooling that feeds older mnemonics into LLVM MC.

Risks: coverage is intentionally narrow, so alias regressions outside this small list would not be caught here. Because it checks only assembly output, it does not test disassembler alias preference in reverse.

Study notes: this file is the quickest way to see naming migrations in GFX12 SOP2. The recurring suffixes are meaningful at the textual API level: `co`/`ci` expose carry-related forms, `nc` marks the 64-bit no-carry naming, and `min/max` now prefer IEEE-flavored `*_num_*` canonical spellings.
