# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Target.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Target.h`
- Purpose: defines the main `ExegesisTarget` architecture interface.
- Important symbols: `PfmCountersInfo`, `CpuAndPfmCounters`, and the large virtual API for register setup, memory/syscall harness generation, snippet generation, runner creation, opcode availability, and state preservation.
- Dependencies: spans benchmark abstractions, perf helpers, validation events, LLVM codegen/MC/IR support, and target parser types.
- Integration role: this is the core portability seam for llvm-exegesis; generic code depends on it for everything architecture-sensitive.
- Risks: many methods default to `report_fatal_error`/`llvm_unreachable`, so partial target implementations fail hard if invoked; some APIs are only meaningful for subprocess memory benchmarking.
- Study notes: the class separates public high-level factory methods from private overridable serial/parallel runner/generator hooks.
