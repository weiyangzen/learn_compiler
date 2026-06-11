# Research: sources/perfetto/include/perfetto/base/time.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/time.h`
- Cross-platform time utility header defining duration aliases and many inline clocks: wall, raw, boot, thread CPU, process CPU, plus helpers like `MkTime`, `TimeGm`, `Rdtsc`, and formatting/timezone declarations.
- Integration is substantial because clock source selection varies by OS/WASM/arch. Risks: some functions are declarations only, suspend-counting support is absent on several platforms, and x86 TSC access is architecture/compiler gated.
