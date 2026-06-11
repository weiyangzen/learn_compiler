# Research: sources/llvm-project/llvm/test/MC/ARM/single-precision-fp.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/single-precision-fp.s`
Negative capability test for a single-precision-only Thumbv8 configuration with `-fp64 -fpregs64 -neon`. It ensures double-precision operations, 64-bit register moves, many `.f64` conversions/selects/rounding ops, and oversized `d` register lists are rejected, while certain `d` register load/store/move forms remain allowed. Integration-wise it verifies nuanced feature gating: “no double precision arithmetic” is not the same as “no `d` register syntax at all.”
