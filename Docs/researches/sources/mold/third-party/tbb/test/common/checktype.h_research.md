# Research: sources/mold/third-party/tbb/test/common/checktype.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/test/common/checktype.h`
Purpose: lightweight lifetime-checking test types. Important symbols: `DestroyedTracker`, templated `CheckType`, `Checker`, and static `check_type_counter`. Dependencies: `config.h`, `<atomic>`, and `CHECK_*` test macros. Integration role: catches use-after-destroy and mismatched construction/destruction in container or algorithm tests. Risks/study notes: object liveness is tracked with a plain enum field, so it is for test assertions rather than thread-safe production use.
