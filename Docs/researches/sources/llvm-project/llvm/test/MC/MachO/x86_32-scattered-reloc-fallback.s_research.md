# Research: sources/llvm-project/llvm/test/MC/MachO/x86_32-scattered-reloc-fallback.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/x86_32-scattered-reloc-fallback.s`
Purpose: regression test for very large section offsets that cannot use 24-bit scattered relocations. Important symbols/configuration: huge `.space` regions, instruction `movl $0, _key64b_9+4`, and byte-pattern checks proving the encoded immediate still carries the correct symbol+addend value. Integration role: protects fallback logic from scattered to normal relocation handling; risk is either assembler crashes or silently wrong immediates.
