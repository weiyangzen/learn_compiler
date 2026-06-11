# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mtbuf_alias.s

Source group: `group-006766-ac4ed9b1da75`
Grouped report: `Docs/researches/groups/group-006766-ac4ed9b1da75_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mtbuf_alias.s`
- Alias-normalization test for MTBUF `d16` mnemonics. It verifies that `tbuffer_*_format_d16_*` spellings assemble and print back as canonical `tbuffer_*_d16_format_*` forms with the expected encoding.
- Important symbols are the alias pairs for load/store and `x`/`xy`/`xyz`/`xyzw` arities. Each case checks both canonicalized pretty-print output and bytes.
- Dependencies are the assembler’s mnemonic alias table and the pretty-printer’s chosen canonical spelling under `-mcpu=gfx1100`.
- Integration role: protects source compatibility for alternate syntax while keeping a single canonical disassembly/MC printing form.
- Risks: coverage is intentionally small, so it proves the alias mechanism exists but not that every operand combination on alias forms behaves identically. Printer canonicalization changes will fail this file even if encoding remains correct.
- Study note: this file is a quick reference for which token order LLVM treats as preferred on output.
