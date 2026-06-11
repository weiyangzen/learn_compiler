# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/UopsBenchmarkRunner.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/UopsBenchmarkRunner.h`
- Purpose: declares the uops-specific benchmark runner.
- Important symbols: constructor fixing benchmark mode to `Benchmark::Uops`, `kMinNumDifferentAddresses = 6`, and override of `runMeasurements`.
- Dependencies: derives from `BenchmarkRunner`, includes `Target.h`.
- Integration role: instantiated by `ExegesisTarget::createUopsBenchmarkRunner`.
- Study notes: the constant hints at memory-address diversity requirements elsewhere in the runner stack, though not used in this file.
