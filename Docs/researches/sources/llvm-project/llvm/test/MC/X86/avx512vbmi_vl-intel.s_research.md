# Research: sources/llvm-project/llvm/test/MC/X86/avx512vbmi_vl-intel.s

Source group: `group-006981-6e3ca01d22b0`
Grouped report: `Docs/researches/groups/group-006981-6e3ca01d22b0_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vbmi_vl-intel.s`
- **Purpose:** Small Intel-syntax MC test for `vpmultishiftqb` encodings, focused on broadcast memory forms and masking/zeroing behavior.
- **Important symbols/configuration:** `RUN` uses Intel syntax explicitly with `-x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`. The only instruction under test is `vpmultishiftqb` with `qword ptr [rcx]{1to2}`, `{1to4}`, and `{1to8}` forms across `xmm`, `ymm`, and `zmm`.
- **Dependencies:** Exercises LLVM’s Intel parser, EVEX encoder, broadcast parsing, mask register handling (`{k1}`), and zeroing decorator parsing (`{z}`).
- **Integration role:** Acts as a focused regression for one AVX-512 VBMI instruction family in Intel syntax, complementing larger AT&T files by pinning exact broadcast and mask encoding behavior.
- **Risks:** Very narrow coverage: one mnemonic, one addressing base, no displacement/index variants, no register-source forms, and no negative parsing tests. It is good for precision but weak as broad feature coverage.
- **Study notes:** The EVEX fourth byte progression is easy to read here: plain/masked/zero-masked forms differ predictably, and vector length is encoded by the `0x18`/`0x38`/`0x58` series for `xmm`/`ymm`/`zmm`. This file is a compact reference for how broadcast width scales with vector length.
