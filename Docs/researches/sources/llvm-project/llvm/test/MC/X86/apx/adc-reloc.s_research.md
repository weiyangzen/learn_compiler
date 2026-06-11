# Research: sources/llvm-project/llvm/test/MC/X86/apx/adc-reloc.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/adc-reloc.s`
- Purpose: relocation-selection test for APX `adc` instructions with symbolic immediates.
- Important symbols/configuration: checks `R_X86_64_8`, `R_X86_64_16`, `R_X86_64_32`, and `R_X86_64_32S` based on operand width/signedness, across plain and memory forms.
- Integration role: covers object-writer behavior for newly supported APX encodings, not just the assembler parser.
- Risks/study notes: ELF/x86_64 specific; useful for spotting width/sign-extension mismatches.
