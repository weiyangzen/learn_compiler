# Research: sources/perfetto/src/trace_processor/importers/common/cpu_tracker.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/cpu_tracker.h`
Purpose: maps machine-local CPU numbers to globally unique `CpuTable::Id` values with stable ordering guarantees.

Important symbols/configuration:
- `kMaxCpusPerMachine = 4096`; `ucpu = machine_id * kMaxCpusPerMachine + cpu`.
- `GetOrCreateCpu` checks bounds, marks `cpu_ids_`, and backfills the optional `cpu` column in the preallocated row.
- `MarkCpuValid` updates the table row but notably does not set the `cpu_ids_` bit.

Dependencies/integration:
- Relies on preallocated `CpuTable` rows inserted by constructor.

Risks/study notes:
- `MarkCpuValid` not setting `cpu_ids_` means a later `GetOrCreateCpu` will repeat the row mutation; harmless but easy to miss.
- Bound checking assumes CPU indices always fit the fixed maximum.
- The id scheme is ABI-like for downstream joins: changing `kMaxCpusPerMachine` would be disruptive.
