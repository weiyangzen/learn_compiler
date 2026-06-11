# Research: sources/llvm-project/llvm/test/MC/Mips/mips64/abiflags.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64/abiflags.s`
Purpose: checks `.MIPS.abiflags` emission for `mips64` + `n64`.
Important symbols/configuration: `.module fp=64`; assembly output must echo that, object output must contain section type `SHT_MIPS_ABIFLAGS` with exact 24-byte payload `00004001...`.
Dependencies/integration: covers assembler-to-object metadata emission and `llvm-readobj` decoding.
Risks: raw section bytes make the test tightly coupled to ABI-flags layout.
Study notes: the first word differs across ISA-revision variants in sibling tests; here it encodes the base `mips64` revision.
