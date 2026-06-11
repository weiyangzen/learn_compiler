# Research: sources/mold/test/export-from-exe.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/export-from-exe.sh`
Purpose: checks executable-defined functions used by a DSO become dynamically exported as needed. Important symbols/config: exe defines `expfn1`/`expfn2`, DSO references `expfn1`; final exe dynsym is expected to include both names. Dependencies/integration: exercises import/export computation for executable-to-DSO calls. Risks/study notes: the fact `expfn2` is also exported suggests broader export policy than “only referenced by DSO”.
