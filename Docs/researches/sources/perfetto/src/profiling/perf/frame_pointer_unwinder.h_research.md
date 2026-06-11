# Research: sources/perfetto/src/profiling/perf/frame_pointer_unwinder.h

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/frame_pointer_unwinder.h`
Declares a lightweight userspace frame-pointer unwinder around `libunwindstack` inputs: `Maps`, mutable `Regs`, and process `Memory`. Key API is `Unwind()`, with error/warning reporting via `LastErrorCode()` and `warnings()`, plus `ConsumeFrames()` to transfer accumulated `FrameData`. It only advertises support for `ARCH_ARM64` and `ARCH_X86_64` despite including RISCV64 register enums, so RISCV-related includes likely support register access elsewhere or planned expansion. Integration-wise this is the alternative unwinding backend selected by the perf unwinder thread; risks are architecture gaps, mutation of `regs_`, and hidden correctness constraints in private helpers (`DecodeFrame`, `IsFrameValid`) whose implementation is not shown here.
