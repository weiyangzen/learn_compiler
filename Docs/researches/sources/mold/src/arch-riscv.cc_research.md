# Research: sources/mold/src/arch-riscv.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/arch-riscv.cc`
- Purpose: Unified RISC-V backend for RV32/RV64 and LE/BE variants, covering relocations, linker relaxation/shrink, PLT, `.eh_frame`, ELF flags, and `.riscv.attributes`.
- Important symbols: instruction encoders `write_{i,s,b,u,j}type`, compressed encoders, `find_paired_reloc`, `is_got_load_pair`, `shrink_section`, ISA-string helpers `parse_arch_string`/`merge_extensions`/`to_string`, `RiscvAttributesSection::{update_shdr,copy_buf}`, `get_eflags`.
- Dependencies/config: `E = MOLD_TARGET`; uses `extra.r_deltas` for section shrink accounting, `ctx.arg.relax`, `EF_RISCV_*` flags, regex parsing for ISA attributes, and many paired HI20/LO12 relocation conventions.
- Integration role: unlike most targets, this backend can shrink input sections during link-time relaxation, so relocation application must track removed bytes and rewritten instruction forms; it also merges per-object ISA metadata into output `.riscv.attributes`.
- Risks: correctness depends on relocation ordering/pairing; missing paired HI20 relocations are fatal; relaxation mutates instruction width and semantics, so bad `r_deltas` handling would corrupt subsequent relocations; `get_eflags` rejects mixed float ABI/RVE objects.
- Study notes: this is one of mold’s most transformation-heavy backends; linker relaxation is not a small optimization here, it is part of normal code generation.
