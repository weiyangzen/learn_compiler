# Research: sources/mold/lib/hyperloglog.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/hyperloglog.cc`
- Purpose: HyperLogLog cardinality estimate implementation.
- Important symbols: `HyperLogLog::get_cardinality`, constants `NBUCKETS=2048`, `ALPHA=0.79402`.
- Dependencies/integration: bucket updates/merges are declared inline in `lib.h`; this file provides only the estimator.
- Risks/study notes: no small-range bias correction is visible here, so estimate quality depends on how the surrounding code uses it.
