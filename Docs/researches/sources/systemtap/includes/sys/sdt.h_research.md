# Research: sources/systemtap/includes/sys/sdt.h

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/includes/sys/sdt.h`
Purpose: full static probe definition API for C, C++, and assembler, emitting a nop plus `.note.stapsdt` metadata describing probe arguments for consumers like SystemTap/gdb. Important symbols are `_SDT_PROBE`, `STAP_PROBE{,1..12}`, variadic `STAP_PROBEV`, `STAP_PROBE_ASM`, DTrace aliases, and the operand/type-sign encoding machinery (`_SDT_ARG`, `_SDT_ARGFMT`, `_SDT_ASM_BODY`, `_SDT_ASM_BASE`); dependencies include compiler builtins, architecture-specific operand templates, `sdt-config.h`, and optional semaphore support. Integration role: this is ABI/binary-tooling critical, because it defines emitted note format, section layout, argument encoding, and compatibility behavior across compilers/architectures. Risks/study notes: heavy macro metaprogramming makes compiler/version portability a concern; operand-width mismatches are explicitly documented, and C++ signedness/type classification is handled via template specializations.
