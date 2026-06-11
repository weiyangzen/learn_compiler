# Research: sources/llvm-project/llvm/test/MC/Disassembler/ARM/armv8.2a-dotprod-a32.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/Disassembler/ARM/armv8.2a-dotprod-a32.s`
Purpose: disassembler feature test for ARM A32 dot-product encodings with and without `+dotprod`. Important content is raw opcode bytes and dual expectations (`vudot/vsdot` vs coprocessor instructions); integration is feature-aware decode tables, with risk around decoding to the wrong ISA extension when the feature bit flips.
