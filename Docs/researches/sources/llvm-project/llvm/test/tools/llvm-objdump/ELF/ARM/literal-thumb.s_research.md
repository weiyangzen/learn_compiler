# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-thumb.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-thumb.s`
Purpose: Thumb v6-M counterpart for literal load annotation. The key configuration is `-triple=thumbv6m`; the test varies instruction address alignment so the same `ldr` form resolves to different immediate comments against `bar`. Integration role is Thumb PC semantics and alignment rounding; risk is subtle +4/+alignment rules.
