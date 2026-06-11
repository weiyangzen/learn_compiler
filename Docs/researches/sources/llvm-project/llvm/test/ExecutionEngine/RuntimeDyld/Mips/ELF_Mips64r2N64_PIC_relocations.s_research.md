# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_Mips64r2N64_PIC_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_Mips64r2N64_PIC_relocations.s`
Purpose: MIPS64 N64 PIC relocation suite for RuntimeDyld. It checks data `R_MIPS_PC32`, call/jump relocations (`R_MIPS_26`, `R_MIPS_PC16`), GP-relative GOT setup for `%gp_rel(main)`, `%got_page/%got_ofst` for `_str`, `%got_disp(var)`, and `%call16(bar)` entries. Dependencies include mapped text sections and an external function object defining `foo`. Integration role: core N64 PIC/GOT/call relocation handling. Risk: MIPS GP conventions and ABI-specific GOT layout make this a high-value but subtle file.
