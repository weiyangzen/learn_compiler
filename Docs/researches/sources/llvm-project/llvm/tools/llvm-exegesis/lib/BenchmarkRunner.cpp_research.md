# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkRunner.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkRunner.cpp`
- Purpose: implements the core benchmark execution pipeline: assemble snippet text, optionally dump/disassemble it, choose an execution backend, run measurements, and normalize results per instruction/per repeated snippet.
- Important symbols:
  - `BenchmarkRunner::FunctionExecutor::runAndSample()` splits composite counters like `P23+P24`, runs each counter, and sums values.
  - `InProcessFunctionExecutorImpl` executes JITted code in-process with `CrashRecoveryContext`, `ScratchSpace`, and target-created `pfm::CounterGroup`.
  - `SubProcessFunctionExecutorImpl` is Linux-only isolation for snippet execution; it uses `fork`, `ptrace`, `socketpair`, `mmap`, CPU affinity, and `SubprocessMemory`.
  - `printAssembledSnippet()` extracts benchmark function bytes, disassembles them with `DisassemblerHelper`, and prints debug previews under LLVM debug channels.
  - `getRunnableConfiguration()` gates work by `BenchmarkPhaseSelector`, captures `BenchmarkResult`, assembles both preview and real snippet variants, and stores the object file.
  - `runConfiguration()` optionally writes the object file, skips measurement for dry phases, executes measurements, then scales raw values into per-instruction and per-snippet metrics.
- Dependencies: `Assembler`, `Target`, `PerfHelper`, `SubprocessMemory`, `DisassemblerHelper`, LLVM object/JIT support, Linux `ptrace`/`mmap`/`rseq` APIs for subprocess mode.
- Integration role: this is the central bridge between snippet generation and concrete measurement runners like latency/uops runners.
- Risks:
  - Subprocess mode is Linux-specific and full of ABI/runtime assumptions: `ptrace`, `SYS_getcpu`, `SYS_rseq`, page alignment, signal semantics.
  - `MAP_FIXED_NOREPLACE` fallback behavior comes from `MmapUtils.h`; on old kernels this may clobber mappings.
  - Validation counter vectors are assumed pre-sized and ordered consistently with target metadata.
  - Debug disassembly relies on successful extraction/decoding of the benchmark function bytes; decode failure truncates output.
- Study notes: trace the call chain `getRunnableConfiguration() -> createFunctionExecutor() -> runMeasurements()` to understand where backend-independent setup ends and metric-specific logic begins.
