# Research: sources/mold/test/symtab-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symtab-dso.sh`
Purpose: ensures executable symbol table still shows unresolved library references like `puts`. Important symbols/config: hello-world executable, `nm` must show `U puts`. Dependencies/integration: ordinary symtab content sanity. Risks/study notes: not about dynsym; about user-visible `nm` output.
