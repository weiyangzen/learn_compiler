# Research: sources/llvm-project/llvm/test/MC/X86/reloc-directive-tlsgd.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/reloc-directive-tlsgd.s`
Purpose: regression that fragment splitting does not break a TLSGD sequence with adjacent `.reloc`. Important symbols: `.Lbase`, repeated `nop`, `leaq tls@TLSGD(%rip), %rdi`, `callq __tls_get_addr@PLT`, and a trailing `.reloc .Lbase, R_X86_64_NONE, .Lbase`. Integration role: ties relocation grouping to instruction-fragment boundaries; risk is misplaced TLSGD/TLSDESC-related relocations when fragments split.
