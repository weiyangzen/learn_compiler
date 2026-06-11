# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-visibility.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-visibility.yaml`
Purpose: checks symbol visibility encoding through `Other` values `STV_DEFAULT`, `STV_INTERNAL`, `STV_HIDDEN`, and `STV_PROTECTED`. Dependency is `llvm-readobj --symbols`; study note: visibility is modeled as `st_other` bits, so this test complements the broader `symbol-stother.yaml` coverage.
