# Research: sources/llvm-project/llvm/test/MC/X86/apx/long-instruction-err.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/long-instruction-err.s`
Negative-only test ensuring the assembler rejects instructions whose encoded length exceeds 15 bytes, including APX forms with segment overrides, address-size interactions, `{nf}`, and `{evex}`. It depends on exact diagnostic text and line references, so it is high-value for encoder guardrails but brittle to wording changes.
