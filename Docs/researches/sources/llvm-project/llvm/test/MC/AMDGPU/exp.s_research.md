# Research: sources/llvm-project/llvm/test/MC/AMDGPU/exp.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/exp.s`
Purpose: main positive export encoding matrix spanning SI through GFX12/GFX13. Important symbols cover `mrt*`, `mrtz`, `pos*`, `done`, all-`off` operand masks, and the mnemonic rename on GFX12 where printed form becomes `export` instead of `exp`. Dependencies are export target encoding, operand-present bit packing, canonical pretty-printing, and generation-specific mnemonic selection. Integration role: anchors binary compatibility and textual disassembly stability for the core export instruction family. Risks/study notes: the GFX12 print rename is the most visible behavior shift; encodings remain the same, so this is both parser and printer coverage.
