# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3-literal.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-literal.s`
- **Purpose:** Cross-generation literal-operand coverage for VOP3 instructions on `gfx900`, `gfx1010`, and `gfx1250`, with GFX9 mostly serving as the “literals not supported here” baseline.
- **Important symbols/configuration:** `RUN` lines set `gfx1010 -mattr=+wavefrontsize64` and `gfx1250 -mattr=+wavefrontsize64,-real-true16`; prefixes `GFX9`, `GFX10`, `GFX1250`, and matching `*-ERR` drive per-generation expectations. Many tests compare identical source syntax across generations to show changed opcodes or changed legality.
- **Dependencies:** Depends on assembler, disassembler, `%extract-encodings`, and exact diagnostic text. The test is also tied to wavefront-size and true16 mode because those change available operand spellings and opcode families.
- **Integration role:** Serves as the general literal policy regression suite for VOP3, documenting that GFX10+ permit VOP3 literals under a “single unique literal” rule while GFX9 generally rejects them.
- **Risks:** Mixed semantic axes make maintenance tricky: a failure may come from generation support, literal encoding, constant bus restrictions, or opcode renumbering. Because the same mnemonic can map to different encodings across GFX10 and GFX1250, backend refactors can create broad churn.
- **Study notes:** This file is best read as a policy matrix: same literal repeated is allowed, different literals are rejected, and some instructions disappear entirely on GFX1250 (`v_mad_legacy_f32`). It also exposes generational opcode drift for the same semantic instruction.
