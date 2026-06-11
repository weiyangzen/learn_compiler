# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/discard-locals.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/discard-locals.yaml`
Purpose: synthetic COFF input for local-symbol discarding tests. Important symbols/configuration: `.text` with relocations to a referenced local and undefined external, locals in both defined/undefined referenced/unreferenced states, and `@feat.00`. Dependencies/integration: intended for `llvm-objcopy` tests that must preserve referenced locals needed by relocations while dropping safe ones. Risks/study notes: relocation-to-local is the key case; removing `local_referenced` would break reloc fixups.
