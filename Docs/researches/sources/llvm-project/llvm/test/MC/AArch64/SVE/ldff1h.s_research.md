# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1h.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1h.s`
Positive SVE-only test for `ldff1h`. The legal surface visible here includes `[sp]` and `[sp, xzr, lsl #1]` aliasing, scalar+scalar `.h/.s/.d`, scalar+vector `.s`/`.d` with `uxtw`/`sxtw` and `lsl #1` where valid, plus vector+immediate `#62`; study it with the diagnostics file to separate allowed widening results from rejected ones.
