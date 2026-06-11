# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/retain-section.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/retain-section.yaml`
- Purpose: tests OSABI-dependent retain flags: GNU `SHF_GNU_RETAIN` and Solaris `SHF_SUNW_NODISCARD`.
- Risks: the flag names are not interchangeable across OSABIs, so wrong combinations fail at flag-value validation rather than later in layout.
