# Research: sources/lttng-ust/src/common/populate.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/populate.h`
- Hidden declarations for populate-policy queries.
- Exposes global and per-CPU policy checks.
- Consumers use this to decide whether shared-memory backing should be prefaulted/populated.
- Study note: this is policy-only; actual allocation behavior lives in ring-buffer/shm code.
