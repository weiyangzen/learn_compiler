# Research: sources/llvm-project/llvm/test/MC/ELF/symver-visibility.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/symver-visibility.s`
Purpose: verifies visibility attributes survive versioning for undefined and defined symbols. Important directives are `.protected`, `.hidden`, and `.symver`; risk is losing ELF visibility bits during symbol-version alias creation.
