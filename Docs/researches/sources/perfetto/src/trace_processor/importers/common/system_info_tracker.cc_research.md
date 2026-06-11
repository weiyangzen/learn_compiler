# Research: sources/perfetto/src/trace_processor/importers/common/system_info_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/system_info_tracker.cc`
Implements transient system info parsing, currently focused on Linux kernel version extraction from uname-like strings. `SetKernelVersion` only accepts `name == "Linux"`, parses major/minor from `release`, and clears state on malformed input; `SetNumCpus` is header-inline. Integration role is lightweight runtime capability/context tracking, not table persistence. Risk: version parsing ignores patch suffixes beyond major/minor and treats any parse failure as “unknown.”
