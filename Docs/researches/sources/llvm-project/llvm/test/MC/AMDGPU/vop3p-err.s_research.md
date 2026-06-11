# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3p-err.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3p-err.s`
- **Purpose:** Negative tests for packed VOP3P modifier syntax and operand legality on `gfx900`.
- **Important symbols/configuration:** Exercises malformed `op_sel` lists, invalid values, unfinished parser TODOs, illegal reuse of regular `neg`/`abs` modifiers on packed instructions, and constant bus restriction failures with SGPR pairs.
- **Dependencies:** Pure assembler diagnostic coverage via `llvm-mc` and `FileCheck`.
- **Integration role:** Protects the specialized VOP3P parser, which has distinct modifier grammar (`op_sel`, `op_sel_hi`, `neg_lo`, `neg_hi`) from normal VOP3 instructions.
- **Risks:** Several `FIXME` comments acknowledge missing diagnostics, so the file intentionally does not fully specify desired behavior yet. That makes it a partial contract rather than complete coverage.
- **Study notes:** The key takeaway is that packed instructions do not share normal input modifier syntax; they use per-half selection/negation fields and stricter constant-bus rules.
