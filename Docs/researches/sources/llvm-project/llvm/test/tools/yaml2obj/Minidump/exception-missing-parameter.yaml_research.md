# Research: sources/llvm-project/llvm/test/tools/yaml2obj/Minidump/exception-missing-parameter.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/Minidump/exception-missing-parameter.yaml`
Purpose: validates strict parameter-count enforcement in a Minidump `Exception` stream when `Number of Parameters` exceeds the listed `Parameter N` keys. Dependency is `not yaml2obj`; study note: the error is emitted against the first missing numbered field.
