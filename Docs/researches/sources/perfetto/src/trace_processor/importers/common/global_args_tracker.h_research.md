# Research: sources/perfetto/src/trace_processor/importers/common/global_args_tracker.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/global_args_tracker.h`
Purpose: globally interns arg sets into the shared `ArgTable`, with duplicate-key resolution and hash-based arg-set deduplication.

Important symbols/configuration:
- `CompactArg` and `Arg` capture logical arg content, with `Arg` adding row-binding metadata.
- `UpdatePolicy` determines same-key behavior: skip or replace.
- `AddArgSet` filters valid args, hashes canonicalized content, reuses existing arg-set ids on digest hit, otherwise writes new arg-table rows.

Dependencies/integration:
- Used by `ArgsTracker::Flush`.
- Writes `tables::ArgTable::Row` entries and uses `TraceStorage::GetIdForVariadicType`.

Risks/study notes:
- Dedup uses only hash lookup, with no visible collision verification; correctness relies on Murmur hash being effectively collision-free in practice.
- `flat_key` is not hashed because it is assumed derivable from `key`; that is a semantic assumption worth remembering.
- Same-key grouping must already be established by caller, as the implementation only compares adjacent entries.
