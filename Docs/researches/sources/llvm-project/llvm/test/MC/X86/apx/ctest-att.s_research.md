# Research: sources/llvm-project/llvm/test/MC/X86/apx/ctest-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/ctest-att.s`
- Purpose: Large AT&T-syntax matrix test for APX `ctest*` conditional-test instructions, including immediate/register vs register/memory forms, all major condition-code variants, `{dfv=of}` decoration, aliasing of `{evex} test*`, and condition-code synonyms.
- Important details: It also enforces x86_64-only support with `# ERROR-COUNT-288`; the EVEX P2 nibble encodes the condition selector while operand width changes mnemonic suffixes `b/w/l/q`. Integration-wise this is dense assembler/parser coverage for a new APX instruction family plus alias handling; main risk is accidental alias/condition collapse because many spellings intentionally map to the same encoding.
