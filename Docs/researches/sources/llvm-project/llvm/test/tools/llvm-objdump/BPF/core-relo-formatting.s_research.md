# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/BPF/core-relo-formatting.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/BPF/core-relo-formatting.s`
- Purpose: Handwritten BPF assembly plus embedded DWARF/BTF/BTF.ext metadata validating `llvm-objdump` formatting of CO-RE relocation annotations under `-d`, `-dr`, `--no-addresses`, and `--adjust-vma`. It models `__builtin_preserve_type_info`, field-offset, and enum-value CO-RE records.
- Dependencies/integration/risk/study notes: Critical integration points are `.BTF`, `.BTF.ext`, line/field relocation entries, and the expected interleaving of relocation comments with instructions. This is high-value study material for how objdump fuses executable instructions with semantic metadata from `BTF.ext`.
