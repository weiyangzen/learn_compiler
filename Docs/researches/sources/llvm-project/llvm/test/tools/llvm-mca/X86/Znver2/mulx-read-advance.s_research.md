# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/mulx-read-advance.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/mulx-read-advance.s`
This is the companion regression for PR51494: `mulxl`/`mulxq` with `%edx/%rdx` as explicit output must still model the implicit source read with the right read-advance, proven by running two iterations and checking the second issue is delayed. The only instruction in each region is `mulx*`, and the important expected behavior is 7-cycle latency, 2.0 throughput, and the second iteration’s `D===eeeeeeeER` timeline. Integration-wise it protects LLVM’s Znver2 dependency model for BMI2 `mulx`; study note: this test is about register dependency semantics, not arithmetic correctness.
