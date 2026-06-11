# Research: sources/mold/src/elf.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/elf.cc`

- Purpose: provides `rel_to_string<E>(u32)` specializations that translate relocation type numbers into readable names for each supported ELF target.
- Important symbols: `unknown_type()` formats unknown relocation IDs as hex; `CASE(x)` reduces the large switch boilerplate; big-endian aliases mostly delegate to the corresponding little-endian implementation (`ARM64BE -> ARM64LE`, `RV32BE -> RV64LE`, etc.).
- Dependencies: entirely driven by the target tags and relocation enums declared in [`elf.h`](/home/sansha/Github/learn_compiler/sources/mold/src/elf.h).
- Integration role: used by `operator<<(std::ostream&, const ElfRel<E>&)` in `elf.h`, so diagnostics and logs print relocation mnemonics instead of raw numbers.
- Risks: this table must stay synchronized with the enum lists in `elf.h`; newly added relocation constants silently degrade to `"unknown (0x...)"`; the duplication-heavy structure is easy to miss during ABI updates.
- Study notes: this file is purely diagnostic/inspection logic, not relocation application logic.
