# Research: sources/llvm-project/llvm/test/ObjectYAML/Offload/malformed-offset.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/Offload/malformed-offset.yaml`
Purpose: negative test for corrupt `EntriesOffset` in the offload binary header. Important risk is reader trust in internal offsets; expected failure is unexpected EOF. Together with the other malformed offload tests, this exercises header sanity checks.
