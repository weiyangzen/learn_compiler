# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/packet-reset-on-label.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/packet-reset-on-label.s`
Purpose: regression test that a label boundary resets Hexagon packet state even if preceding bytes look like a non-terminated packet. Key setup is a real `{ nop }`, then raw `.long 0x7f004000`, then label `bar:` with a two-instruction packet. Integration role is robust state recovery while disassembling arbitrary bytes; risk is sticky packet state across labels.
