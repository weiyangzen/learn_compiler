# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-hardcode.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-hardcode.s`
- Purpose: verifies the assembler avoids inserting padding between raw hardcoded bytes and following branches/calls.
- Important symbols/configuration: `.byte 0x2e` before `jmp`, `.byte 0x66` before a TLS-style `call`.
- Integration role: protects semantic safety in the presence of user-injected raw prefix bytes.
- Risks/study notes: hardcoded bytes are opaque to higher-level logic, so this is a high-risk area for unsafe rewrites.
