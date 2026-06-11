# Research: sources/llvm-project/llvm/test/MC/AMDGPU/wave_any.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/wave_any.s`
- Purpose/config: same wavefront-sensitive instruction family as `wave32.s`, but assembled with both wave sizes enabled simultaneously and only positive checks.
- Key coverage/integration/risk: demonstrates canonicalization toward wave-size-agnostic encodings/pretty-printing, e.g. defaulting many forms to `vcc_lo`; useful study companion to `wave32.s` for “both modes allowed” behavior.
