# Research: sources/mold/test/arch-loongarch64-relax-tlsdesc.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-loongarch64-relax-tlsdesc.sh`
LoongArch64 TLSDESC relaxation test with two TLS variables at different offsets. Non-relaxed output should retain full sequences; relaxed output should shrink one access more aggressively than the other. It covers distance/offset-aware TLS descriptor optimization.
