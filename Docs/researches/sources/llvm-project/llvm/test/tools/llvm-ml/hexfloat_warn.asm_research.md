# Research: sources/llvm-project/llvm/test/tools/llvm-ml/hexfloat_warn.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/hexfloat_warn.asm`
Purpose: same hex-float sign case without `/WX`, expecting a warning and positive value emission. Important symbols/configuration: checks `.long 1067869798` after warning. Dependencies/integration: warning path plus deterministic encoding of sign-ignored float literals. Risks/study notes: ensures behavior is warning-only by default.
