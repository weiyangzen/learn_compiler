# Research: sources/llvm-project/llvm/test/ObjectYAML/Offload/malformed-entries-count.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/Offload/malformed-entries-count.yaml`
Purpose: negative test for corrupt offload container header data via huge `EntriesCount`. Integration is `yaml2obj | obj2yaml` expecting EOF/truncation while reading. Study note: this validates binary reader bounds checks rather than YAML parser behavior.
