# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-bf16-64-att.s

Source group: `group-006968-32a1740f25c8`
Grouped report: `Docs/researches/groups/group-006968-32a1740f25c8_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-bf16-64-att.s`
Purpose: MC-layer encoding regression test for AVX10.2 BF16 instructions in 64-bit AT&T syntax. The `RUN:` line drives `llvm-mc -triple x86_64 --show-encoding` and pipes output to `FileCheck`, so this file verifies exact assembled bytes rather than runtime behavior.

Important configuration and symbols:
- Test harness: `llvm-mc`, `FileCheck`, `-triple x86_64`, `--show-encoding`.
- Encoding dimensions covered systematically:
  - Register widths: `xmm`, `ymm`, `zmm`.
  - EVEX masking/zeroing: bare form, `{%k7}`, `{%k7} {z}`.
  - Memory addressing: RIP-relative, base+index*scale, large positive displacements, negative displacements, disp8-scale boundary cases.
  - Broadcast forms: `{1to8}`, `{1to16}`, `{1to32}` where applicable.
  - Immediate-controlled ops using `$123`.
- Instruction families covered include arithmetic (`vaddbf16`, `vsubbf16`, `vmulbf16`, `vdivbf16`, `vmaxbf16`, `vminbf16`), comparisons/classification (`vcmpbf16`, `vcomisbf16`, `vfpclassbf16*`), transcendental/transform ops (`vgetexpbf16`, `vgetmantbf16`, `vreducebf16`, `vrndscalebf16`, `vrcpbf16`, `vrsqrtbf16`, `vsqrtbf16`, `vscalefbf16`), and the full BF16 FMA/FMSUB/FNMA/FNMSUB 132/213/231 variants.

Dependencies and integration role:
- Depends on LLVM X86 MC assembler/parser/encoder support for AVX10.2 BF16 mnemonics, EVEX prefixes, masking, broadcast, and AT&T operand ordering.
- Acts as a backend conformance test in LLVM’s `llvm/test/MC/X86` suite. If instruction definitions or EVEX encoding logic change, this file is meant to catch byte-level regressions immediately in CI.

Risks and gaps visible from this file:
- Encode-only coverage: it does not check disassembly, execution semantics, diagnostics, or feature gating failures.
- Highly repetitive manual enumeration creates copy/paste risk; a wrong expected byte can hide a broader pattern issue or create noisy churn during refactors.
- Coverage is limited to `x86_64` AT&T syntax; no Intel-syntax companion behavior is shown here.
- Immediate operands are fixed to a single sample value (`123`), so only encoding placement is exercised, not value-space edge cases.

Study notes:
- The file is easiest to read as a matrix: each mnemonic is tested across vector widths, then memory forms, then mask/zero/broadcast variants.
- EVEX prefix byte changes track width/mask/zero/broadcast state; the opcode byte stays stable within an instruction family.
- Displacements like `2032/4064/8128` and `-512/-1024/-2048` appear chosen to exercise compressed-disp addressing boundaries for `xmm/ymm/zmm` memory operands.
- `vfpclassbf16x/y/z` memory mnemonics are notable: they distinguish width-specific memory forms, while register forms stay under `vfpclassbf16`.
