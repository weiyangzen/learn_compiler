# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/X86Counter.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/X86Counter.cpp`
- Purpose: implements an LBR-based perf counter for X86 throughput/latency sampling when libpfm and Linux support are available.
- Important symbols: `X86LbrPerfEvent`, `X86LbrCounter`, helper functions `pollLbrPerfEvent`, `copyDataBuffer`, `parseDataBuffer`, `checkLbrSupport`, `readOrError`, `doReadCounter`.
- Dependencies: Linux `perf_event` mmap protocol, libpfm/perfmon headers, LLVM endian utilities, and `pfm::CounterGroup`.
- Integration role: selected by the X86 target when `--x86-lbr-sample-period` is requested, replacing normal counter creation.
- Risks: hardcoded event config is Skylake-specific per comment; parser assumes sample format/layout; `Page.data_tail` is read but not written back, so ownership semantics depend on how the perf ring is used.
- Study notes: the counter filters branch samples to entries whose `from/to` fall within the measured function’s byte range.
