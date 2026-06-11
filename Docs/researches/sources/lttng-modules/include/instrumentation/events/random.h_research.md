# Research: sources/lttng-modules/include/instrumentation/events/random.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/random.h`
- Purpose: Instruments entropy injection, mixing, credit/debit accounting, extraction, reads, and pseudo-random generation.
- Important symbols/configuration: Heavy version branching around 5.17 and 5.9 changes; many events switch between older `pool_name`-annotated signatures and newer pool-agnostic ones, with reusable classes for mix/extract/get-random operations.
- Dependencies/integration: Tied to kernel random subsystem tracepoint ABI; includes `linux/writeback.h` only for common type definitions.
- Risks/study notes: The biggest study point is semantic evolution of the random subsystem itself, especially the disappearance of named pools in newer branches; field sets are not directly comparable across versions.
