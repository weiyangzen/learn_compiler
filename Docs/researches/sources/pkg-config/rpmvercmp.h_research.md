# Research: sources/pkg-config/rpmvercmp.h

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/rpmvercmp.h`
- Purpose: declaration header for the RPM-derived version comparator.
- Important symbols: `int rpmvercmp(const char *a, const char *b);`
- Dependencies: none beyond standard C inclusion by consumers.
- Integration role: thin API boundary used by `pkg.c`.
- Risks/study notes: semantics are nontrivial and live entirely in the implementation/comments; header alone does not document RPM edge cases beyond return convention.
