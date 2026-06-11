# Research: sources/perfetto/src/trace_processor/util/elf/binary_info.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/elf/binary_info.h`
Purpose: public interface for lightweight binary metadata extraction. Key ABI is `enum BinaryType { kElf, kMachO, kMachODsym }`, `struct BinaryInfo { build_id, load_bias, type; }`, plus `IsElf` and `GetBinaryInfo`. Integration role: consumers can stay format-agnostic and inspect an optional result from raw bytes. Study note: `build_id` is optional even on successful parses, so callers cannot assume symbol identity is always present.
