# Research: sources/llvm-project/llvm/test/MC/AArch64/no-fp-errors.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/no-fp-errors.s`
Purpose: negative diagnostic matrix for AArch64 when `fp-armv8` is disabled, plus some NEON-only cases.
Important symbols/configuration: `not llvm-mc -triple aarch64-none-eabi -mattr=-fp-armv8`; uses `--implicit-check-not error` so only expected diagnostics should appear.
Dependencies/integration: exercises feature gating across scalar FP loads/stores, vector register accesses, `fmov`, FP sysregs (`FPCR`/`FPSR`), NEON ops, fullfp16+NEON ops, and alias forms like `uxtl.8h`.
Risks/study notes: broad surface-area regression net; it intentionally checks column positions and requirement strings (`fp-armv8`, `neon`, `fullfp16 neon`), so wording changes in diagnostics will break it.
