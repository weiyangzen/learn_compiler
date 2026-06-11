# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzu-diagnostics.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzu-diagnostics.s`
Purpose: negative MC test for SME2 `fcvtzu` parsing and diagnostics on AArch64.

Important symbols/configuration: single `RUN` uses `not llvm-mc -triple=aarch64 -show-encoding -mattr=+sme2` piped to `FileCheck`; cases target invalid vector lists and invalid element suffixes. The expected diagnostics distinguish generic `invalid operand for instruction` from the more specific “2 consecutive SVE vectors, first vector multiple of 2, matching element types”.

Dependencies: `llvm-mc`, `FileCheck`, AArch64 SME2 feature enablement.

Integration role: locks down assembler-side operand validation quality for the two-register-list `fcvtzu` form so future parser/tablegen changes do not weaken error specificity.

Risks/study notes: diagnostics are intentionally mixed between generic and specific errors, so backend matcher ordering matters. The valid list rule here is stricter than mere adjacency: alignment and element-type matching are part of the contract.
