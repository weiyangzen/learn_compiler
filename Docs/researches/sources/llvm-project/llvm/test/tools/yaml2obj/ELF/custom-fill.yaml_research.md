# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/custom-fill.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/custom-fill.yaml`
- Purpose: documents the synthetic `Fill` chunk type, which emits file bytes and participates in layout/program-header spans without becoming a real ELF section header.
- Important rules: `Size` is mandatory, `Pattern` is optional and can be empty, fills can be named and referenced by `ProgramHeaders`, duplicate fill names are rejected, `Offset` cannot go backward, and fills can force segment `p_filesz` growth and consume virtual/file space like ordinary non-`NOBITS` data.
