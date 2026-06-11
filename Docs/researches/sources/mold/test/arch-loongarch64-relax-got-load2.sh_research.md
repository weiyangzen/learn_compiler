# Research: sources/mold/test/arch-loongarch64-relax-got-load2.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-loongarch64-relax-got-load2.sh`
Negative counterpart to the previous test: odd alignment of `foo` must prevent relaxation to `pcaddi`. It ensures relocation relaxers honor alignment constraints, not just range.
