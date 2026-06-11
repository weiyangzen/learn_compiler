# Research: sources/llvm-project/llvm/test/MC/RISCV/rve-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rve-invalid.s`
Negative suite for RV32E/RV64E register restrictions, showing x16-x31 and related ABI names must be rejected on assembly and show as `<unknown>` when disassembled with `+e`. It also checks compressed forms that would otherwise reference disallowed registers; this is strong ABI/profile validation for the reduced-register architecture.
