# Research: sources/mold/test/arch-x86_64-address-equality.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-address-equality.sh`
Ensures function-pointer equality works across DSO calls under PIE, even with relaxation enabled/disabled. The assembly returns `&bar`; runtime expects it equals `bar`, which stresses canonical-PLT/address-equality handling.
