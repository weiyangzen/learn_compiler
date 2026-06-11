# Research: sources/llvm-project/llvm/test/tools/yaml2obj/GOFF/GOFF-header-end.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/GOFF/GOFF-header-end.yaml`
Purpose: byte-level golden test for minimal GOFF output with only `ArchitectureLevel: 1`, checking both the header record and module-end record. Integration is `od` plus `FileCheck`; study note: this locks ABI layout, not semantic behavior.
