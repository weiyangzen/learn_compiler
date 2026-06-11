# Research: sources/mold/third-party/zstd/programs/datagen.h

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/datagen.h`
- Purpose: C/C++ compatible declaration header for synthetic data generation.
- Important symbols/configuration: exports `RDG_genBuffer()` and `RDG_genStdout()` with deterministic `(matchProba, litProba, seed)` semantics documented in comments.
- Dependencies: minimal, only `stddef.h`.
- Integration role: small shared interface used by benchmarking and any CLI command that emits synthetic corpora.
- Risks: API contract relies on caller discipline for buffer sizing and sensible probability ranges; no error return path is exposed.
- Study notes: the documentation clarifies intended semantics better than the implementation comments, especially that `litProba == 0.0` selects an internal default.
