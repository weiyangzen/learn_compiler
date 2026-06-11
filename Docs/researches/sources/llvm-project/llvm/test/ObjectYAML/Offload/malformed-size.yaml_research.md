# Research: sources/llvm-project/llvm/test/ObjectYAML/Offload/malformed-size.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/Offload/malformed-size.yaml`
Purpose: negative test for a forged overall offload `Size`. Integration role is identical: emit malformed binary, ensure `obj2yaml` fails safely. Risk area is size-based overread.
