# Research: sources/perfetto/src/profiling/perf/frame_pointer_unwinder.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/perf/frame_pointer_unwinder.cc`
- Purpose: implements a lightweight frame-pointer-based unwinder for selected architectures as an alternative to DWARF unwinding.
- Important symbols/config: `FramePointerUnwinder::{Unwind,TryUnwind,DecodeFrame,IsFrameValid}`, arch-specific FP register selection for ARM64/X86_64/RISCV64.
- Dependencies/integration: depends on map lookup, process memory reads, `unwindstack::Elf` symbolization, and architecture enums/register layouts; integrates as a perf unwinding strategy for sampled userspace stacks.
- Risks/study notes: only supports a subset of architectures; correctness depends on valid frame-pointer chains and aligned stacks; on failure it records `ERROR_UNSUPPORTED` or `ERROR_INVALID_MAP` rather than attempting fallback inside this file.
