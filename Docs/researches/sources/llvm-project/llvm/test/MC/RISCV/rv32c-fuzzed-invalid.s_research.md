# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32c-fuzzed-invalid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32c-fuzzed-invalid.s`
Assert-enabled fuzz-regression corpus for compressed-instruction parsing under `+c,+f,+d`. The cases are intentionally malformed and mostly target immediate ranges, register classes, and operand counts; the integration value is parser hardening and crash prevention more than user-facing semantics.
