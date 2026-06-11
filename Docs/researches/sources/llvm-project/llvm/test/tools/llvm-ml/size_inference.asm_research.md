# Research: sources/llvm-project/llvm/test/tools/llvm-ml/size_inference.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/size_inference.asm`
Purpose: negative test showing structure field references do not always provide enough size inference for instructions. Important symbols/configuration: `FOO` with `DWORD` and byte array field, then invalid `mov eax, ...byte_field` variants. Dependencies/integration: operand typing and memory-size inference. Risks/study notes: documents a deliberate limitation or strictness: byte-field references do not auto-widen to satisfy `mov eax`.
