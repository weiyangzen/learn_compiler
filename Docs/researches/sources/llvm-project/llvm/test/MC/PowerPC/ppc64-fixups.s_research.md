# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-fixups.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-fixups.s`
Purpose: exhaustive MC test for PPC64 symbol modifier parsing, fixup kind selection, emitted encodings, and ELF relocation mapping across big- and little-endian targets. Important symbols are `target`, `base`, `.TOC.@tocbase`, `__tls_get_addr`, and the `ERR`-guarded invalid expressions; it covers branch fixups, 16-bit/DS-form address pieces, TOC/GOT/TLS/DTPREL/TPREL families, and data relocations in `.data`. Dependencies/integration: `llvm-mc`, `llvm-readobj`, and FileCheck; this is effectively a spec for how the PowerPC assembler maps operand suffixes like `@ha`, `@toc@l`, `@got@tlsgd`, etc. Risks/study notes: the test is dense and brittle by design, especially around endianness-specific fixup offsets and addends; it is a good index of supported relocation spellings and where assembly-time constant folding must win over relocation emission.
