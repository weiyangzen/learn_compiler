# Research: sources/perfetto/src/profiling/perf/regs_parsing.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/regs_parsing.cc`
Converts perf-sampled register payloads into the correct `unwindstack::Regs` subclass. Key pieces are `PerfUserRegsMask()` for configuring perf sampling masks, `ArchForAbi()` for downshifting 64-bit daemon arch to 32-bit sampled ABI where supported, `RawRegisterData` as an intermediate dense array, and `ToLibUnwindstackRegs()` for per-arch conversion. It explicitly handles ARM/ARM64, x86/x86_64, and RISCV64, including the ARM64-to-ARM32 PC fixup when sampling 32-bit userspace from a 64-bit kernel. Main risks are ABI/header coupling to kernel UAPI register numbering and unsupported scenarios like 64-bit samples on 32-bit daemons.
