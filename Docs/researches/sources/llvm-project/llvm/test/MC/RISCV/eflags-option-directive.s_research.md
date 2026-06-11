# Research: sources/llvm-project/llvm/test/MC/RISCV/eflags-option-directive.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/eflags-option-directive.s`
- Purpose: ensures `.option arch, +c` does not set ELF header flags by itself.
- Important symbols/config: `llvm-readelf -h` must report `Flags: 0x0`.
- Dependencies/integration: probes interaction between assembly-time `.option arch` and ELF `e_flags` synthesis.
- Risks/study notes: this protects against conflating parser-local architecture options with object-level ABI flags.
