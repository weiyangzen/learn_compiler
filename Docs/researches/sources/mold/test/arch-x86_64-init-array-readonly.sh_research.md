# Research: sources/mold/test/arch-x86_64-init-array-readonly.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-init-array-readonly.sh`
Regression for canonicalizing `.init_array` type even when assembler flags differ. A hand-edited read-only `.init_array`-typed section must still participate correctly and execute both initializers, matching `canonicalize_type`/section merging behavior.
