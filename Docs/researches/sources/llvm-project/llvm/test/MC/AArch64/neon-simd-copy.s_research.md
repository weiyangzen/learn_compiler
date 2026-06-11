# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-simd-copy.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-simd-copy.s`
Purpose: broad lane-copy/move/duplicate coverage for AdvSIMD: `ins`, `smov`, `umov`, vector-to-vector lane insert, `dup` from element, and `dup` from general-purpose registers, with `mov` aliases accepted in many places. Important symbols are FileCheck alternations like `{{mov|ins}}` and `{{mov|dup}}`, plus mixed `w`/`x` GPR sources. Integration role is high-value alias/parser coverage at the SIMD<->GPR boundary; risk is no invalid lane index tests. Study note: this file clearly separates four copy directions: main->vector lane, vector lane->main, vector lane->vector lane, and broadcast.
