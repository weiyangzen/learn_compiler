# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-ISA31-pcrel-reloc.s

Source group: `group-006930-ac68abf75f6d`
Grouped report: `Docs/researches/groups/group-006930-ac68abf75f6d_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-ISA31-pcrel-reloc.s`
- Purpose: relocation test for ISA 3.1 PC-relative prefixed addressing, verifying that `@pcrel` and `@got@pcrel` lower to `R_PPC64_PCREL34` and `R_PPC64_GOT_PCREL34`.
- Important symbols/configuration: runs `llvm-mc -filetype=obj` for both `powerpc64le` and `powerpc64`, then `llvm-readobj -r`; key symbols are local function `local`, external-style function `external`, local object `locvalue`, and unresolved `evalue`.
- Dependencies: depends on assembler object emission, relocation selection, ELF64 PowerPC relocation naming, and FileCheck matching of both stderr (`MC-NOT: error: invalid variant`) and relocation dumps.
- Integration role: bridges parser/assembler semantics with ELF relocation records, so it is more linker/object-format focused than pure encoding tests.
- Risks: relocation offsets are asserted at `0x0` and `0x20`, so unrelated layout changes in emitted function bodies could break the test; it does not validate final linked code generation.
- Study notes: `plwa 3, locvalue@PCREL(0), 1` covers direct PC-relative access, while `pld 3, evalue@got@pcrel(0), 1` plus `lwa 3, 0(3)` models GOT-indirect access.
