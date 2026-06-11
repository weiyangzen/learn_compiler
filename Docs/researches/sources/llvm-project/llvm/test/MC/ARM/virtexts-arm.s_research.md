# Research: sources/llvm-project/llvm/test/MC/ARM/virtexts-arm.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/virtexts-arm.s`
Purpose: ARM-mode virtualization-extension encoding test for `hvc` immediates and predicable `eret` forms. Important feature is `-mattr=virtualization`; unlike Thumb, ARM `eret` is checked under multiple condition codes. Integration role is encoder plus predication coverage for virtualization instructions.
