# Research: sources/mold/test/arch-x86_64-z-rewrite-endbr.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-z-rewrite-endbr.sh`
Checks `-z rewrite-endbr` when functions are in separate sections. Non-address-taken functions `foo` and `bar` should have `endbr64` rewritten to `nop`, while `main` remains unchanged. This ties back to address-significance analysis.
