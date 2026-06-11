# Research: sources/llvm-project/llvm/test/MC/X86/SHA-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SHA-32.s`
- Purpose: 32-bit encoding coverage for Intel SHA extensions: `sha1msg1/2`, `sha1nexte`, `sha1rnds4`, `sha256msg1/2`, `sha256rnds2`.
- Important coverage: memory and register source forms, immediate byte on `sha1rnds4`, and varied addressing modes including absolute disp32 and indexed memory.
- Integration role and risks: strong opcode-map coverage for `0f 38` and `0f 3a` families. Visible risk: one duplicated `sha1msg1 %xmm1, %xmm1` block has an incomplete `CHECK: encoding: [0x0f,` line before the full check, which weakens readability and may hide accidental formatting issues.
