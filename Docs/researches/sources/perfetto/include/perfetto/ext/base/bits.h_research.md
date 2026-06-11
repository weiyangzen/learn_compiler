# Research: sources/perfetto/include/perfetto/ext/base/bits.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/bits.h`
- Bit-manipulation helpers for count-leading/trailing zeros and `AllBitsSet`, with x64 optimized implementations using `_lzcnt`/`_tzcnt` when `PERFETTO_X64_CPU_OPT` is enabled, compiler builtins otherwise, and MSVC fallbacks.
- Integration is performance-sensitive low-level support used by containers like `flat_hash_map`. Risks: ISA-specific intrinsics require matching build flags and architecture assumptions.
