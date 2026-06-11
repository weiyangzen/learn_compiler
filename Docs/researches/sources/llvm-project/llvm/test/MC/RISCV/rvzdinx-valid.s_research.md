# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzdinx-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzdinx-valid.s`
Purpose: verifies raw encodings and round-trip disassembly for `+zdinx` instructions. Important config/symbols: fused ops, arithmetic, `fsqrt`, sign-injection/min-max, conversions, compares/classify, integer conversions, and all rounding modes (`rne/rtz/rdn/rup/rmm/dyn`). Dependencies/integration: validates assembler encoding and objdump decode consistency across RV32/RV64; risk/study note: strong opcode coverage, but no negative diagnostics or relocation forms.
