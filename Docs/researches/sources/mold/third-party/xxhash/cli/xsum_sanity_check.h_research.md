# Research: sources/mold/third-party/xxhash/cli/xsum_sanity_check.h

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/cli/xsum_sanity_check.h`
Purpose: public CLI-side declaration surface for the sanity-check module. Important symbols: `XSUM_sanityCheck()` and `XSUM_fillTestBuffer()`, both exported through `XSUM_API`; types come from `xsum_config.h`. Dependencies/integration: included by `xxhsum.c` and likely benchmark code so both can reuse the same deterministic buffer generator and preflight tests. Risks/study notes: header documents that `XSUM_sanityCheck()` may exit the process and that `XSUM_fillTestBuffer()` values must stay stable, which matters for benchmark repeatability and vector generation.
