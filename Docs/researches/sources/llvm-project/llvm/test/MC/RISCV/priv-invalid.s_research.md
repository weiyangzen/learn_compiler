# Research: sources/llvm-project/llvm/test/MC/RISCV/priv-invalid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/priv-invalid.s`
Negative privileged/hypervisor instruction parsing tests on rv32. It rejects stray operands on fence/return instructions and enforces strict zero-offset memory syntax for `hlv*`, `hlvx*`, and `hsv*`; the main risk is exact parser diagnostic text, but the integration value is proving operand-class enforcement.
