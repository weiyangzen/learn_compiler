# Research: sources/llvm-project/llvm/test/MC/RISCV/xaifet-amo-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xaifet-amo-valid.s`
Purpose: exhaustive positive-and-gated coverage for `+xaifet` AMO, load/store, and CSR space on RV64 only. Important symbols/config: many `aif.amo*` scalar and SIMD memory ops, acceptance of both `(reg)` and `0(reg)` forms, large CSR name surface like `aif.matp` and `aif.tensor_*`, and explicit failure when extension is absent or on RV32. Dependencies/integration: broad MC parser/encoder/disassembler coverage for a vendor extension plus CSR-name gating; risk/study note: huge surface area, but mostly spot checks rather than combinatorial validation.
