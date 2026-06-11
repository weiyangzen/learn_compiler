# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrAliases.td

Source group: `group-006587-dfc93624ce23`
Grouped report: `Docs/researches/groups/group-006587-dfc93624ce23_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrAliases.td`
- Purpose: assembler-facing aliases, synthetic instructions, and mnemonic compatibility mappings.
- Important symbols/configuration: alias multiclasses for integer/FP/register-condition branches and moves; synthetic aliases like `cmp`, `jmp`, `call`, `tst`, `ret`, `retl`, `restore`, `save`, `set`, `setsw`, `setx`, `inc/dec`, bit-test/set/clear/toggle, `clr`, `mov`, `cas/casx`, `signx`, and `pause`; many GNU/Solaris mnemonic aliases; `EmitPriority` controls printing preference.
- Dependencies: underlying instruction defs from the main SPARC `.td` files plus predicates such as `HasV9`, `Is64Bit`, `HasHardQuad`, and `HasOSA2011`.
- Integration role: mostly parser/printer surface rather than optimizer/codegen core, but it defines the textual ISA users see and the spellings accepted by inline asm / MC layers.
- Risks: alias density means round-tripping can be non-obvious, especially where `%ncc` is accepted as `%icc` or `%xcc` depending on mode. Some aliases intentionally do not print back (`EmitPriority = 0`), so source spelling and disassembly spelling may differ. There is also a visible comment typo around `save`/`restore`, which is harmless to codegen but confusing for readers.
- Study notes: this file is the quickest way to map `SPCC` condition encodings to human mnemonics and to understand why machine opcodes seen in MIR/disassembly may not match original assembly spelling.
