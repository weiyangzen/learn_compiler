# Research: sources/mold/test/arch-loongarch64-relax-call36.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-loongarch64-relax-call36.sh`
LoongArch call relaxation regression. Without relax, `pcaddu18i`-based long call sequences must remain; with relax, they should shrink to `bl`/`b` when in range while preserving behavior. This maps directly to `shrink-sections.cc` relaxation goals.
