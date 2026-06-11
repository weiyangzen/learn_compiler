# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-flag-manipulation-instructions.s

Source group: `group-007024-b858f9a1f9d6`
Grouped report: `Docs/researches/groups/group-007024-b858f9a1f9d6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-flag-manipulation-instructions.s`
Purpose: direct in-file llvm-mca test for flag-manipulation instructions and their side-effect classification.

Important symbols/configuration: inline instructions `setf8`, `setf16`, `rmif`, `cfinv`, `axflag`, `xaflag`; `RUN` uses `-instruction-tables`. Every instruction is checked as `1` uOp, latency `1`, throughput `1.00`, and flagged with `HasSideEffects (U)`. Resource pressure is spread over scalar/flag-related units rather than vector units: totals show activity on `C1PUnitM0/M1` and `C1PUnitS0`-`S5`, none on `V0/V1`.

Dependencies/integration role: self-contained except for `llvm-mca` and `FileCheck`. This test anchors the machine model’s treatment of architectural-flag instructions as side-effecting, single-cycle ops.

Risks/study notes: the wide per-instruction pressure pattern across many scalar resources is unusual compared with simpler instruction-table tests and could be fragile if backend resource modeling is refactored. Good file to study when tracing how llvm-mca marks instructions as side-effecting even without memory access.
