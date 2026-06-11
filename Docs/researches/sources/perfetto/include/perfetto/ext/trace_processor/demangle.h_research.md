# Research: sources/perfetto/include/perfetto/ext/trace_processor/demangle.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/demangle.h`
Declares `demangle::Demangle(const char*)`, returning `std::unique_ptr<char, base::FreeDeleter>`. The dependency on `base::FreeDeleter` makes ownership explicit: returned strings are `malloc`-allocated, not `new[]`. Risk/study point: callers must handle null/empty pointer on failure and C-string lifetime semantics rather than `std::string`.
