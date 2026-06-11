# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3-literal-gfx1250.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-literal-gfx1250.s`
- **Purpose:** Focused literal-operand test matrix for GFX1250 VOP3-family instructions, including round-trip disassembly and literal uniqueness/constant-bus restrictions.
- **Important symbols/configuration:** `RUN` lines use `-mcpu=gfx1250 -mattr=+real-true16`; prefixes `GFX1250` and `GFX1250-ERR` separate valid encodings from parser/semantic failures. The repeated rule under test is “only one unique literal operand is allowed,” even when the same literal appears in multiple operand positions.
- **Dependencies:** Uses `llvm-mc`, `%extract-encodings`, and a second `llvm-mc -disassemble` pass, so this file checks both assembly emission and disassembly spelling. It also depends on real-true16 mode for low-half operand spellings like `v0.l`.
- **Integration role:** Pins GFX1250 opcode numbers and operand encodings that differ from earlier generations, and verifies that literal reuse, sign/abs modifiers, and packed low-half syntax survive assembler/disassembler round-trip.
- **Risks:** Error tests are sensitive to column numbers and exact restriction wording. The file mixes inline-constant cases with literal-extension cases, so backend changes in literal-vs-inline selection can require widespread updates.
- **Study notes:** Useful patterns here are repeated same-literal acceptance, different-literal rejection, and constant-bus rejection when a literal and multiple SGPR sources compete. GFX1250 also shows more aggressive e32/e64 form differences for some 64-bit instructions than older files.
