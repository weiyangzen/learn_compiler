# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-cmov.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-cmov.s`
- Purpose: exhaustive Lunarlake-P test for conditional moves across all condition codes and widths (`w`, `l`, `q`), each in register and memory-source forms.
- Important content: every register-source `cmov` is modeled as 1 uOp, latency 1, throughput 0.17; every memory-source `cmov` stays 1 uOp but jumps to latency 5, throughput 1.33, and `MayLoad`.
- Integration/risk/study: this is a large table-shaped regression ensuring scheduler uniformity across condition variants. Study note: the model intentionally ignores condition-code-specific timing differences and treats the family uniformly; only the source kind matters.
