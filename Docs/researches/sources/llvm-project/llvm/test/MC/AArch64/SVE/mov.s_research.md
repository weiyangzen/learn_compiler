# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/mov.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mov.s`
Purpose: positive coverage for nearly every SVE `mov` family: scalar broadcast from GPR/SP, Z-to-Z alias, immediate splats with canonical signed rendering, predicated immediate splats, merging (`/m`) forms, predicate copies, indexed lane broadcast aliases, and MOVPRFX compatibility. Study note: this file is a key reference for alias canonicalization; many source spellings intentionally disassemble to different printed forms.
