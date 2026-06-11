# Research: sources/llvm-project/llvm/test/MC/AsmParser/llvm_section_types.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/llvm_section_types.s`
Verifies ELF section type spellings like `@llvm_bb_addr_map`, `@llvm_lto`, and `@llvm_cfi_jump_table` both round-trip in assembly and materialize as expected `SHT_LLVM_*` types. Integration role is LLVM-specific ELF section metadata support.
