# Research: sources/llvm-project/llvm/test/MC/Sparc/Relocations/relocation-specifier-pic.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/Relocations/relocation-specifier-pic.s`
Purpose: compare PIC and non-PIC relocation kinds produced by the same SPARC V9 source. Visible dependencies are `--position-independent`, GOT/PLT patterns (`_GLOBAL_OFFSET_TABLE_`, `AGlobalVar`, `.LC0`, `bar`, `value`), and relocation-family switches such as `PC22/PC10` vs `HI22/LO10`, `GOT22/GOT10`, and `WPLT30` vs `WDISP30`; integration role is relocation-mode selection.
