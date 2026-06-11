# Research: sources/perfetto/src/trace_processor/importers/common/cpu_tracker.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/cpu_tracker.cc`
Purpose: initializes per-machine CPU rows and populates optional CPU metadata.

Important symbols/configuration:
- Constructor preallocates `kMaxCpusPerMachine` rows in `CpuTable`, filling only `machine_id`.
- `SetCpuInfo` calls `GetOrCreateCpu`, then mutates processor string, cluster id, and optional capacity.

Dependencies/integration:
- Uses `MachineTracker` to derive machine-specific `ucpu_offset_`.
- Writes directly into `CpuTable`.

Risks/study notes:
- Preallocation is a deliberate storage/layout tradeoff to preserve ordering between `cpu` and `ucpu`.
- Large fixed preallocation can be memory-heavy across many machines.
