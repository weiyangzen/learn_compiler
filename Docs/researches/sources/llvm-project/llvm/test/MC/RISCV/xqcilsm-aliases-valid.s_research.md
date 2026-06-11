# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilsm-aliases-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilsm-aliases-valid.s`
Alias-oriented test for `xqcilsm` load/store-multiple forms with omitted zero offsets. It verifies `(xN)` syntax prints as `0(base)` for `qc.swm`, `qc.swmi`, `qc.setwm`, `qc.setwmi`, `qc.lwm`, and `qc.lwmi`, while preserving the same encodings. Integration role is memory-syntax sugar coverage. Risk: no range or invalid cases here; that is delegated to sibling files. Study note: immediate forms encode a count-like field in the second operand, not a byte offset.
