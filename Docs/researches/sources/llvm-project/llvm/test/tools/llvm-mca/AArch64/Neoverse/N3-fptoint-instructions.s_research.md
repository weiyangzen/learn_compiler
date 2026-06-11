# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N3-fptoint-instructions.s

Source group: `group-007040-f202b55a54fd`
Grouped report: `Docs/researches/groups/group-007040-f202b55a54fd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N3-fptoint-instructions.s`

Purpose: instruction-table regression for floating-point rounding-to-integer instructions on Neoverse N3. It validates `frint32x`, `frint32z`, `frint64x`, and `frint64z` across `v0.2d`, `v0.2s`, and `v0.4s` forms.

Important symbols/configuration: the `RUN` line again uses `-instruction-tables` with `%p/../Inputs/fptoint-instructions.s`. The checked data shows `2d` and `2s` forms as `1` uOp, `3` latency, `1.00` throughput; `4s` forms expand to `2` uOps, `4` latency, `2.00` throughput.

Dependencies/integration role: depends on the shared llvm-mca/FileCheck test flow and on the external input file. Its role is to pin the N3 scheduler description for these FP-to-int rounding operations.

Risks: all visible resource pressure lands on `N3UnitV0` only, with no `N3UnitV1` usage. That asymmetry is a key detail; if the backend starts dual-issuing or redistributing these ops, this test will catch it. The width-based jump from 1 to 2 uOps for `v0.4s` is another easy regression point.

Study notes: compared with the FP16FML and I8MM files, this one is narrower and highlights a different modeling choice: these instructions are vector-FP operations, but they are not balanced across both vector units in the current N3 model.
