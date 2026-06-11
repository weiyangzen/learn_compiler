# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/PerfHelper.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/PerfHelper.cpp`
- Purpose: libpfm/perf_event integration and dummy-counter fallback.
- Important symbols:
  - `pfmInitialize()/pfmTerminate()`
  - `PerfEvent` encodes a pfm event string into `perf_event_attr`.
  - `ConfiguredEvent` opens and reads a Linux perf event fd.
  - `CounterGroup` groups one main event plus validation counters under a shared schedule/enable state.
  - Dummy event path returns fixed value `42`.
- Dependencies: optional `libpfm`, Linux `perf_event_open`, `ioctl`, `read`.
- Integration role: target-created counters ultimately use this abstraction.
- Risks:
  - Behavior changes sharply when `HAVE_LIBPFM` is off; many methods devolve to stubbed errors/dummy values.
  - Reads fail if counters were not fully scheduled; this is surfaced as `PerfCounterNotFullyEnabled`.
  - Filtering by `FunctionBytes` is in the API but the basic implementation ignores it.
- Study notes: validation counters are just additional grouped counters, not a separate measurement mechanism.
