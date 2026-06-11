# Research: sources/llvm-project/llvm/test/MC/X86/CLFSH-64.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/CLFSH-64.s`
- Purpose: 64-bit `clflush` encoding regression test.
- Important symbols/config: Covers core x86-64 memory addressing variants only.
- Dependencies: x86-64 address encoder, legacy `0f ae /7` support.
- Integration role: Ensures the 64-bit assembler path emits the same opcode with correct ModRM/SIB/displacement bytes.
- Risks: Minimal register variety; no RIP-relative form shown.
- Study notes: Simple file for separating address-form logic from instruction-specific complexity.
