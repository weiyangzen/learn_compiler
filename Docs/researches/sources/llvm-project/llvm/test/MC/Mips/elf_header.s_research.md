# Research: sources/llvm-project/llvm/test/MC/Mips/elf_header.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_header.s`
Broad structured header/flags test using named `FileCheck` prefixes instead of raw hex. Important dimensions are ELF32 vs ELF64, endianness, ABI (`O32`, `N32`, `N64`), CPU arch tags (`EF_MIPS_ARCH_*`), `EF_MIPS_32BITMODE`, `EF_MIPS_CPIC`, optional `EF_MIPS_MACH_OCTEON`, and `EF_MIPS_NAN2008`; the many `FIXME` lines document unsupported or intentionally skipped combinations. Integration role is the readable high-level counterpart to `elf_eflags.s`; risk is large matrix complexity and duplicated policy coverage.
