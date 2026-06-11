# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r3/valid-xfail.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r3/valid-xfail.s`
Purpose: known-missing valid r3 instructions.
Important symbols/configuration: identical structure to r2 XFAIL, with additional MDMX-style `alnv.ob` entries.
Dependencies/integration: backlog tracker for higher-revision implementation gaps.
Risks: duplicated XFAIL lists across revisions can drift independently.
Study notes: suggests little new assembler support landed specifically for r3 in this area.
