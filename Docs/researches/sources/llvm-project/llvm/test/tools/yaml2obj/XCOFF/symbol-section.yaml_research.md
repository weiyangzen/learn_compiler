# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/symbol-section.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/symbol-section.yaml`
Purpose: tests XCOFF symbol-to-section references via `Section`, `SectionIndex`, or both, including mismatch detection, non-existent section names, and acceptance of invalid numeric indexes that later break readers. Integration is split between `yaml2obj` diagnostics and `llvm-readobj` diagnostics; study note: YAML validation only checks what it can resolve locally.
