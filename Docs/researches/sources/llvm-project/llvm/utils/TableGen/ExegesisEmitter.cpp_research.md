# Research: sources/llvm-project/llvm/utils/TableGen/ExegesisEmitter.cpp

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/ExegesisEmitter.cpp`
- Purpose: emits llvm-exegesis PMU/perf counter metadata from `ProcPfmCounters` and `PfmCountersBinding` records.
- Data collection:
  - `collectPfmCounters` walks all `ProcPfmCounters`, validates unique non-empty `ResourceName`s within each definition, and builds a global sorted map `counter name -> index`.
  - `ExegesisEmitter` also enforces exactly one `Target` subclass.
- Generated content:
  - `emitPfmCounters` emits:
    - `TargetPfmCounterNames[]`
    - optional flat `TargetPfmIssueCounters[]`
    - one `PfmCountersInfo` object per `ProcPfmCounters` def
    - per-definition validation counter arrays sorted by `EventNumber`
  - `emitPfmCountersLookupTable` emits sorted `CpuAndPfmCounters[]` bindings by `CpuName`.
- Important symbols:
  - `ValidationCounterInfo` is a local sortable helper.
  - `getPfmCounterId` resolves generated-name table indices and fails hard if a counter name was never collected.
- Integration role: backend entry is `gen-exegesis`; emitted data is lookup-oriented and target-specific.
- Risks:
  - Many schema violations are fatal: missing target uniqueness, empty `ResourceName`, duplicate `ResourceName`, unknown counter names.
  - Ordering of `PfmCounterNameTable` is lexical by `StringRef` because `std::map` is used; emitted IDs are therefore stable but not source-order based.
- Study notes: offsets into the flat issue-counter table are tracked incrementally via `IssueCountersTableOffset`, so reading emitted arrays together is necessary.
