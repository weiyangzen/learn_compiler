# Research: sources/sysprof/src/libsysprof/sysprof-kallsyms-symbolizer.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-kallsyms-symbolizer.h`
- Purpose: public API for kernel symbolization.
- Key symbols: constructors `sysprof_kallsyms_symbolizer_new()` and `_new_for_symbols(GInputStream*)`.
- Dependencies/integration: allows either embedded capture file content or an external symbol stream from another machine.
- Risks/study notes: external-stream constructor is important for cross-machine analysis where `/proc/kallsyms` was not captured.
