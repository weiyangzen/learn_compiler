# Research: sources/llvm-project/llvm/test/MC/ARM/negative-immediates.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/negative-immediates.s`
Purpose: comprehensive positive coverage for ARM and Thumb negative-immediate canonicalization across `ADC/ADD/AND/BIC/CMP/CMN/MOV/MVN/ORR/ORN/SBC/SUB`, including wide Thumb encodings and literal `#-13` syntax. Dependencies/integration: it locks the rewrite strategy to inverse or complement instructions and pairs every success with a `+no-neg-immediates` rejection path; the main risk is breadth, since many instructions share the feature but rewrite differently.
