# Research: sources/llvm-project/llvm/test/MC/X86/apx/imul-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/imul-att.s`
- Purpose: Comprehensive AT&T-syntax APX `imul` coverage for immediate forms (`6b/69`), unary implicit-result forms, 2-operand forms, 3-operand APX destination forms, register and memory sources, and `{nf}` variants.
- Important details: It spans byte through qword, distinguishes short vs full immediates, and enforces x86_64-only support with `# ERROR-COUNT-64`. Integration role is major because `imul` exercises many encoding families and APX destination-generalization; risk is high around operand-form disambiguation and immediate-size/relocation behavior.
