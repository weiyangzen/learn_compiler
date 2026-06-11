# Research: sources/mold/test/arch-x86_64-ifunc-alias.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-ifunc-alias.sh`
Static-link regression where multiversioned `foo` is also stored in a function pointer. `foo()` and `p()` must agree, covering ifunc alias/canonicalization in static outputs.
