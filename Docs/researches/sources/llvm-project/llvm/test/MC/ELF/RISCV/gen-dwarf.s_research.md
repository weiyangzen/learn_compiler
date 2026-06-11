# Research: sources/llvm-project/llvm/test/MC/ELF/RISCV/gen-dwarf.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/RISCV/gen-dwarf.s`
Purpose: integration test that RISC-V linker relaxation constraints are respected in `.eh_frame`, `.debug_line`, and `.debug_rnglists`. Important symbols are `foo`, `bar`, `.Lpcrel_hi0`, relaxable `auipc/lw`, CFI directives, and the relocation checks for `ADD16/SUB16`, `SET6/SUB6`, `SET_ULEB128/SUB_ULEB128`; integration is DWARF emission under relaxable code generation, with high risk around using relocatable DWARF encodings instead of size-optimized but non-relax-safe forms.
