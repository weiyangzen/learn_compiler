# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/Target.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/Target.cpp`
- Purpose: full X86 specialization of `ExegesisTarget`, including opcode filtering, serial/parallel snippet generation tweaks, register constant loading, Linux subprocess-memory/syscall harness generation, and optional LBR counter support.
- Important symbols: `isInvalidMemoryInstr`, `isInvalidOpcode`, `generateLEATemplatesCommon`, `X86SerialSnippetGenerator`, `X86ParallelSnippetGenerator`, `ConstantInliner`, `X86SavedState`, and `ExegesisX86Target` with many overrides (`setRegTo`, `fillMemoryOperands`, `generateMemoryInitialSetup`, `configurePerfCounter`, `generateInstructionVariants`, etc.).
- Dependencies: deep dependence on X86 MC opcode/register classes, generated X86 exegesis tables, Linux syscalls/mmap on supported builds, and perf/LBR support when enabled.
- Integration role: this is the architecture backend that makes X86 benchmarking practical, from snippet shape decisions to subprocess address-space manipulation and CPU-state save/restore.
- Risks: many capabilities are Linux/x86_64-only; unsupported register classes return empty init sequences from `setRegTo`; opcode screening is conservative and string/opcode-form based, so coverage gaps are easy; subprocess harness code assumes page-size/address-space semantics and raw syscalls.
- Study notes: LEA is treated specially in both serial and parallel modes; x87 handling diverges by benchmark mode; optional `x86-disable-upper-sse-registers` deliberately trades search space for frontend simplicity.
