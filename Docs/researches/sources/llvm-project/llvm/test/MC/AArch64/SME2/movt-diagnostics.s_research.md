# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/movt-diagnostics.s

Source group: `group-006719-6f8b15de8ebf`
Grouped report: `Docs/researches/groups/group-006719-6f8b15de8ebf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/movt-diagnostics.s`
- Purpose: negative test for SME2 `movt`, validating indexed access into `zt0` and rejecting noncanonical tuple-register syntax.
- Important symbols/configuration: the `RUN` line is the standard `not llvm-mc ... -mattr=+sme2 | FileCheck`; checks assert the specific index constraint text “multiple of 8 in range [0, 56]” and the parser error for `zt1`.
- Dependencies: SME2 parser support for `movt xN, zt0[idx]` and `movt zt0[idx], xN`, especially tuple-register recognition and immediate-range checking.
- Integration role: guards the front-end contract for the tiled tuple register operand, ensuring only `zt0` is accepted and only legal byte offsets are parsed.
- Risks/study notes: this is narrow but important because `zt0` is syntactically unusual; the test suggests the parser treats invalid tuple names as tokenization/grammar failures rather than semantic operand mismatches.
