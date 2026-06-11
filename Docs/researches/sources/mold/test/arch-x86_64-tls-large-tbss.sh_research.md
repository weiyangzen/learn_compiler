# Research: sources/mold/test/arch-x86_64-tls-large-tbss.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-tls-large-tbss.sh`
Regression for large `.tbss` plus `.tcommon`. Runtime writes/reads near the end of the TLS object and expects zeroed neighbors, covering TBSS size/layout and zero-initialization.
