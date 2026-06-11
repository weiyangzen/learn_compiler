# Research: sources/llvm-project/llvm/test/ObjectYAML/Offload/binary.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/Offload/binary.yaml`
Purpose: round-trip a single `!Offload` container member with explicit image kind, offload kind, key/value metadata, and raw content. Important symbols are `Members`, `ImageKind`, `OffloadKind`, `Flags`, `String`, and uppercase-normalized `Content`. Risk: content hex normalization and metadata string preservation.
