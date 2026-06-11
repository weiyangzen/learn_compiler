# Research: sources/perfetto/src/trace_processor/util/elf/binary_info.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/elf/binary_info.cc`
Purpose: parses raw mapped binaries to derive build ID, load bias, and binary type for ELF and 64-bit Mach-O. Important internals are `InRange`, templated `GetElfLoadBias`/`GetElfBuildId`, Mach-O header structs, `IsMachO64`, and `GetMachOBinaryInfo`; public entrypoints are `IsElf` and `GetBinaryInfo`. Dependencies are local `elf.h`, base alignment/logging, and raw memory parsing; integration role is symbolization/debug-info plumbing that needs build IDs and address normalization. Risks/study notes: bounds checks rely on truncated `size` and a TODO explicitly says large ETM register files can defeat trust in those checks; Mach-O parsing assumes 64-bit little-endian layout and does not validate command sizes against zero/overlap beyond coarse bounds.
