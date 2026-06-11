# Research: sources/llvm-project/llvm/test/ObjectYAML/Offload/malformed-version.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/Offload/malformed-version.yaml`
Purpose: verify invalid offload format `Version: 3` is rejected as invalid data rather than misparsed. This is the version-gating check for the offload reader. Study note: unlike offset/count/size corruption, this is semantic header validation.
