# Research: sources/perfetto/src/profiling/perf/regs_parsing.h

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/regs_parsing.h`
Public API for perf register handling. `PerfUserRegsMaskForArch()` returns the bitmask that event setup must request from perf, and `ReadPerfUserRegsData()` parses the variable-length raw sample buffer, advancing the caller’s pointer. Integration role is between perf record parsing and stack unwinding setup. Study note: correctness depends on the caller using the matching register mask described in the header comment.
