# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-CMOV32rr.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-CMOV32rr.s`
Purpose: latency-mode test for condition-code immediate handling in `CMOV32rr`. Important bits: duplicate, loop, and min repetition modes all must print a `CMOV32rr ... i_0x...` form. Dependencies/integration: validates snippet generation for flag-dependent instructions. Risks/study notes: exact chosen condition code is intentionally unconstrained.
