# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/aux-aligntype.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/aux-aligntype.yaml`
Purpose: exercises XCOFF `AUX_CSECT` encoding via `SymbolAlignment`, `SymbolType`, and combined `SymbolAlignmentAndType`, with both round-trip checks and validation failures. Dependencies are `yaml2obj`, `obj2yaml`, and `FileCheck`; study note: range enforcement is strict (`alignment < 32`, `type < 8` elsewhere), and combined-field specification is mutually exclusive with split fields.
