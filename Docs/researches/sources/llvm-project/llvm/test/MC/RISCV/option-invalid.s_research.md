# Research: sources/llvm-project/llvm/test/MC/RISCV/option-invalid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-invalid.s`
Negative parser/semantic coverage for `.option`. It checks missing identifiers, malformed `.option arch` token streams, unknown extensions, unmet extension dependencies, incompatible extension combinations, unknown-option warnings, empty `.option pop`, and cross-XLEN arch switches; this file is the frontend contract for option-state validation.
