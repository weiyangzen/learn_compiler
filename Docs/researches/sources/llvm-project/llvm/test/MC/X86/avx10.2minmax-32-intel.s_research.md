# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-32-intel.s

Source group: `group-006970-7de8ac5405e5`
Grouped report: `Docs/researches/groups/group-006970-7de8ac5405e5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-32-intel.s`
- Purpose: Intel-syntax version of the 32-bit AVX10.2 `vminmax*` encoding tests.
- Configuration: `-triple i386 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`. It checks Intel operand order and modifier placement while reusing the same underlying opcode coverage.
- Important symbols: same packed/scalar minmax families as the AT&T file, always with immediate `123`; Intel syntax places the immediate last and keeps `{sae}` inline before that immediate where supported.
- Coverage focus: masks, zeroing, SAE, broadcasts, scalar vs packed memory forms, and varied 32-bit addressing expressions such as `[esp + 8*esi + 268435456]`, `[2*ebp - 512]`, and broadcasted `[eax]{1toN}` operands.
- Dependencies and integration role: validates the Intel parser/printer path for AVX10.2 min/max instructions, complementing the AT&T file so syntax regressions do not hide behind a shared encoder.
- Risks: same positive-only limitation as the AT&T file; no negative parsing cases and no execution semantics. Because this is largely a syntax mirror, a shared mistake across both files could still miss a deeper semantic issue.
- Study notes: good reference for Intel syntax ordering of EVEX decorations and for comparing how scalar `{sae}` forms differ textually from packed broadcast forms while still mapping to the same core opcode families.
