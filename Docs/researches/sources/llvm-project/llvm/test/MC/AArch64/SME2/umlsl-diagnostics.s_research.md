# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsl-diagnostics.s

Source group: `group-006724-b9b4b3a92af9`
Grouped report: `Docs/researches/groups/group-006724-b9b4b3a92af9_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsl-diagnostics.s`
- Purpose: negative operand-validation test for SME2 `umlsl`.
- Configuration: `RUN:` invokes `not llvm-mc ... -mattr=+sme2`; no `sme-i16i64` is needed because visible forms target `za.s`.
- Important checks: invalid vector-list lengths, wrong grouped forms, restricted indexed source register failures, invalid `w8..w11` selector enforcement, bad tile-slice ranges, wrong destination suffix, and out-of-range halfword lane indices.
- Dependencies/integration: guards the assembler matcher and diagnostic layer for `umlsl`, complementing the acceptance tests in `umlsl.s`.
- Risks: diagnostic-text coupling is strong; parser refactors that preserve behavior can still require test updates.
- Study notes: compared with `umlall-diagnostics.s`, this file exposes the narrower halfword-based operand rules for `umlsl`, including the `[0,7]` lane bound for `.h` indexed sources.
