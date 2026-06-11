# Research: sources/llvm-project/llvm/test/MC/Mips/relocation.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/relocation.s`
Large relocation matrix for 32-bit MIPS plus a microMIPS text section. It exercises fixup selection, endian-dependent encodings, object relocations, TLS forms, GOT/CALL/Page/Ofst variants, R6 PC-relative relocations, and mixed text/data/local/external symbols (`foo`, `bar`, `foo_mm`, `long_mm`); this is effectively a specification test for MC-layer MIPS relocation lowering, with explicit FIXME/placeholder comments marking unsupported or undocumented cases.
