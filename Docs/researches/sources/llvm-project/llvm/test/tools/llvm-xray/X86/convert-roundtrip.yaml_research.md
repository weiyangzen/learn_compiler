# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/convert-roundtrip.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/convert-roundtrip.yaml`
Purpose: tests XRay trace format conversion from YAML to raw and back. Important behavior is that the reconstructed YAML includes derived `function: '1'` and empty `data: ''` fields while preserving the header. Dependencies are `llvm-xray convert` in both directions. Integration role is serialization compatibility coverage; risk is strict textual dependence on emitter formatting/schema.
