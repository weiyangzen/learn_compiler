# Research: sources/perfetto/src/base/cpu_info.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/cpu_info.cc`
- Purpose: parses `/proc/cpuinfo` into structured `CpuInfo` records and exposes `ReadCpuInfo()`.
- Important symbols: `ParseCpuInfo`, `ReadCpuInfo`, ARM-specific keys (`CPU implementer`, `CPU part`, etc.), and feature-bit packing via `kCpuInfoFeatures`.
- Dependencies/integration/risks/study notes: parser behavior is line-format-sensitive and Linux-centric. The feature bitmask ABI is tied to allowlist ordering, and ARM64 `arm_cpuid` construction depends on partial field presence; malformed or nonstandard `/proc/cpuinfo` content will silently yield incomplete records.
