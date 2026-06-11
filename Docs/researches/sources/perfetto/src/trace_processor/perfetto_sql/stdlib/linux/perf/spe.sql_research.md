# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/spe.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/spe.sql`
Purpose: exposes ARM SPE records with decoded boolean event flags.

Important symbols/configuration: `linux_perf_spe_record` selects from `__intrinsic_spe_record`, projecting timing, addresses, latencies, operation metadata, and many bitmask-derived booleans.

Dependencies: SPE intrinsic table.

Integration role: normalized public view for ARM SPE analysis.

Risks/study notes: two fields use bit 17 (`tme_transaction` and `sve_partial_pred`), which looks suspicious from the visible code; typo `recenty_fetched` is part of the exposed schema unless fixed elsewhere.
