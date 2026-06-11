# Research: sources/perfetto/src/profiling/perf/frame_pointer_unwinder_unittest.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/frame_pointer_unwinder_unittest.cc`
Unit tests build fake `unwindstack::Regs` and `Memory` implementations to exercise `FramePointerUnwinder` without live `/proc` state. `RegsFake::set_fp` models ABI-specific FP registers for ARM64, x86_64, and RISCV64; `MemoryFake` is byte-addressable and partial-read aware, matching unwinder expectations. Coverage checks unsupported-arch rejection, invalid-map failure when `Maps` is empty, and a minimal valid x86_64 frame chain with a mapped return PC. Study note: tests confirm externally visible behavior and supported-arch policy, but do not expose stack validation or symbol-resolution semantics because the `.cc` implementation is absent.
