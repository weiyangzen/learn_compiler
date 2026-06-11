# Research: sources/mold/third-party/tbb/.github/labeler.yml

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/tbb/.github/labeler.yml`
Purpose: path-based labeler configuration.

Important symbols/configuration: assigns the `allocator` label when changed files match `src/tbbmalloc/**/*`, `src/tbbmalloc_proxy/**/*`, or `test/tbbmalloc/**/*`.

Dependencies/integration: complements issue-body labeling with file-pattern labeling.

Risks/study notes: scope is allocator-only; other subsystems need separate rules elsewhere.
