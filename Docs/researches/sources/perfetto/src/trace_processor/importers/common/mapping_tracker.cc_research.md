# Research: sources/perfetto/src/trace_processor/importers/common/mapping_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/mapping_tracker.cc`
Implements mapping lifecycle and lookup for kernel, user, dummy, and JIT-delegated mappings. Key behaviors: `CreateKernelMemoryMapping` distinguishes main kernel vs modules, `CreateUserMemoryMapping` trims overlaps and attaches any overlapping `JitCache`, `FindUserMappingForAddress` falls back to synthesizing a JIT mapping if no static mapping exists, and `AddJitRange` retrofits existing user mappings with JIT delegates. Dependencies include `AddressRangeMap`, `VirtualMemoryMapping` subclasses, `JitCache`, and `BuildId` matching. Risks: overlap semantics are destructive and timestamp-free, JIT overlap handling is explicitly TODO, and `FindUserMappingForAddress` can allocate/synthesize on lookup.
