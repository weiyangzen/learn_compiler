# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-small-data-fixups.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-small-data-fixups.s`
- Purpose: validates Mach-O relocations for small-width data differences involving symbols in `.byte` and `.short` expressions.
- Important symbols/config: `foo`, `bar`, and `baz` define data; `foo - bar` is emitted into 8-bit and 16-bit fields; test runs `llvm-mc -filetype=obj` then `llvm-readobj -r`.
- Dependencies: Darwin Mach-O object writer, relocation selection for subtractor/unsigned relocation pairs, and section offset accounting.
- Integration role: protects linker-facing object emission for symbol-difference expressions in small data fields.
- Risks: relocation layout is target-format specific and brittle to emitter changes; no positive linkage/runtime validation beyond relocation table contents.
- Study notes: both `.byte` and `.short` generate paired `ARM64_RELOC_SUBTRACTOR` + `ARM64_RELOC_UNSIGNED`, differing only by relocation offset/length metadata.
