# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-binding.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-binding.yaml`
Purpose: simple parser/encoder coverage for symbol `Binding` values `STB_LOCAL`, `STB_GLOBAL`, and `STB_WEAK`. It depends on `llvm-readobj --symbols`; study note: this is a smoke test for enum parsing rather than layout edge cases.
