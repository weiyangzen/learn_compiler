# Research: sources/llvm-project/llvm/test/ObjectYAML/ELF/llvm-section-types.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/ELF/llvm-section-types.yaml`
Purpose: verify ELF support for LLVM-specific section types `SHT_LLVM_OFFLOADING` and `SHT_LLVM_LTO`. Dependencies are `yaml2obj`, `llvm-readobj --sections`, and `obj2yaml`; the test checks both numeric type values and YAML symbolic names, plus `SHF_EXCLUDE`. Risk/study note: this is a narrow ABI test for nonstandard ELF constants, so failures usually mean enum tables drifted.
