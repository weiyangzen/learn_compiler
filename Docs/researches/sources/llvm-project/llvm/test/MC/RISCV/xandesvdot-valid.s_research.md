# Research: sources/llvm-project/llvm/test/MC/RISCV/xandesvdot-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xandesvdot-valid.s`
Purpose: positive-and-gated coverage for Andes vector dot-product extension. Important symbols/config: `nds.vd4dots/vd4dotu/vd4dotsu.vv`, each with and without `v0.t` masking. Dependencies/integration: validates vector masked/unmasked encodings and extension gating on both XLENs; risk/study note: focused on one instruction family.
