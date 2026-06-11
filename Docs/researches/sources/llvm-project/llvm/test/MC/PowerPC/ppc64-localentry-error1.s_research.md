# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-localentry-error1.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-localentry-error1.s`
Purpose: negative test for `.localentry` operand validation. Important symbols are `sym` and external `remote_sym`; it checks that the localentry value must be an absolute power of two, not an arbitrary integer or non-absolute symbol reference. Integration role: protects assembler diagnostics for ELFv2 local entry metadata. Risk/study note: tiny file, but it captures two separate semantic validators that could regress independently.
