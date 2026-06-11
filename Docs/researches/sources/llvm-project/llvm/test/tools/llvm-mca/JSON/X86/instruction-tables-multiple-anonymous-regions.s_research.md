# Research: sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/instruction-tables-multiple-anonymous-regions.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/instruction-tables-multiple-anonymous-regions.s`
- Purpose: JSON-schema regression for multiple unnamed `LLVM-MCA-BEGIN/END` regions on Haswell, using `-instruction-tables` and both stdout and `-o` file modes.
- Important visible checks: three anonymous regions are emitted in `CodeRegions`, each with empty `"Name": ""`, per-instruction latency/uOp/throughput data for `addl`, and `SimulationParameters`/`TargetInfo`. The `RUN` pipeline normalizes JSON with Python before `FileCheck`.
- Integration/risk/study notes: this test is about region splitting and JSON stability. A notable visible schema detail is that `ResourcePressureInfo` includes a synthetic aggregate row indexed after the last real instruction; consumers/tests must not assume every `InstructionIndex` maps directly to an element of `"Instructions"`.
