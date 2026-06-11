# Research: sources/llvm-project/llvm/test/MC/Mips/macro-la-64bit.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-la-64bit.s`
- Purpose: exhaustive `la` macro test for 64-bit address/immediate synthesis on `mips64r2` and `mips64r6`.
- Key config: covers bare constants, base+offset forms, symbolic addresses, `extern_sym`, `.option pic0`, and addend variants `+8/-8`.
- Important symbols: `%highest/%higher/%hi/%lo` relocation families, `dsll/dsll32/dsrl32`, `daddu`, scratch `$1` when destination aliases base.
- Integration role: checks exact instruction selection for 64-bit constant decomposition and non-PIC absolute symbol address formation.
- Risks/study notes: aliasing cases like `la $5, extern_sym($5)` force full scratch-register build; N64-style relocation stacking is central ABI-sensitive behavior here.
