# Research: sources/mold/test/arch-x86_64-z-dynamic-undefined-weak.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-z-dynamic-undefined-weak.sh`
Negative test for `-z dynamic-undefined-weak` on a non-PIE executable. Taking the address of weak undefined `foo` should fail because a copy relocation cannot be created, covering the special-case logic explained in `claim_unresolved_symbols`.
