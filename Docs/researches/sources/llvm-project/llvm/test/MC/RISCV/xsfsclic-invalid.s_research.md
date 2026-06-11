# Research: sources/llvm-project/llvm/test/MC/RISCV/xsfsclic-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsfsclic-invalid.s`
Feature-gating test for experimental supervisor CLIC CSR names under `-experimental-xsfsclic`. It mirrors the machine CLIC invalid file but for `sf.stvt`, `sf.snxti`, `sf.sintstatus`, and scratch CSRs. Integration role is supervisor CSR-name gating coverage. Risk: no encoding behavior is tested here. Study note: the separation from `xsfmclic` shows LLVM models machine and supervisor CSR namespaces as separate feature gates.
