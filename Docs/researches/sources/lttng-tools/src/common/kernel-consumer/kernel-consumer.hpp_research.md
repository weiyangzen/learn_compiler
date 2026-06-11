# Research: sources/lttng-tools/src/common/kernel-consumer/kernel-consumer.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/kernel-consumer/kernel-consumer.hpp`
- Purpose: public interface for kernel consumer operations.
- Important symbols/config: exported snapshot, command receive, stream receive, data-pending, and metadata sync functions; `KERNEL_CTF_SPEC_MAJOR/MINOR` advertise tracer format expectations.
- Dependencies/integration/risks: thin declaration layer for the implementation above; the ABI/version constants matter when interfacing with kernel tracer output.
