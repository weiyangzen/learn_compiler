# Research: sources/llvm-project/llvm/test/MC/SystemZ/gnu-attributes.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/gnu-attributes.s`
- Purpose: positive round-trip test for a valid SystemZ `.gnu_attribute` directive in both textual asm emission and object contents.
- Important symbols/configuration: `-filetype=asm` and `-filetype=obj` RUN lines; attribute is `.gnu_attribute 8, 2`; object check disassembles the `.gnu.attributes` section bytes.
- Dependencies: attribute emission into ELF `.gnu.attributes`, asm pretty-printing, and objdump byte display.
- Integration role: confirms MC layer writes the target attribute in the expected ELF encoding, not just reprints source text.
- Risks: only one attribute/value pair covered; byte-level section checks are sensitive to format-version changes.
- Study notes: the object-byte dump shows actual GNU attributes section layout, not just the directive surface syntax.
