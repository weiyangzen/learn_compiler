# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/yaml2obj/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/yaml2obj/BUILD.gn`
Defines `yaml2obj` with only `ObjectYAML` and `Support`. Role is the inverse of `obj2yaml`, turning YAML object descriptions into binaries. Risk/study: format-specific behavior must live behind `ObjectYAML`; ABI/output correctness is test-driven.
