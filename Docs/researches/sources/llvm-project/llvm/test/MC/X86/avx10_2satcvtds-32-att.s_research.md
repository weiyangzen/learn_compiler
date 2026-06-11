# Research: sources/llvm-project/llvm/test/MC/X86/avx10_2satcvtds-32-att.s

Source group: `group-006972-0d0c44fbc419`
Grouped report: `Docs/researches/groups/group-006972-0d0c44fbc419_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10_2satcvtds-32-att.s`
Purpose: 32-bit AT&T-syntax MC encoding test for AVX10.2 saturating/truncating FP-to-int conversion instructions, both scalar and packed. It checks exact bytes for scalar `sd/ss` conversions and packed `pd/ps` to signed/unsigned integer vector conversions.

Important symbols/configuration:
- `RUN:` invokes `llvm-mc -triple i386 --show-encoding`.
- Scalar families:
  - `vcvttsd2sis`, `vcvttsd2usis`
  - `vcvttss2sis`, `vcvttss2usis`
  - SAE-covered register forms and multiple 32-bit memory addressing cases
- Packed families:
  - `vcvttpd2dqs/qqs/udqs/uqqs`
  - `vcvttps2dqs/qqs/udqs/uqqs`
- Width-specific destination behavior is explicit:
  - `pd`/`ps` sources feed `xmm/ymm/zmm` destinations depending on element/result width
  - broadcasts like `{1to2}`, `{1to4}`, `{1to8}`, `{1to16}` reflect source element size and destination vector width
- Some mnemonic suffix variants in memory forms (`...x`, `...y`) distinguish narrower/wider memory-source forms for the same base conversion family.

Dependencies/integration role:
- Exercises X86 MC parsing and EVEX encoding for AVX10.2 sat-convert instructions in AT&T syntax and 32-bit mode.
- Important for feature work around signed/unsigned saturation, truncation semantics, SAE acceptance, and broadcast/compressed-displacement encodings.

Risks:
- This is the densest file in the subset; mnemonic families differ by a single letter, so copy/paste drift is a real maintenance risk.
- SAE legality is instruction-shape dependent; incorrect acceptance/rejection could slip through if only encoding strings are updated mechanically.
- Suffix distinctions such as `...x`/`...y` are easy to misread without nearby instruction definitions.

Study notes:
- The file naturally splits into scalar scalar-destination tests first, then packed destination matrices.
- Signed vs unsigned conversions are usually opcode-adjacent (`0x6d` vs `0x6c` patterns recur).
- Broadcast counts track the number of destination lanes generated from a scalar memory element; that is a good way to reason about why `{1to2}` vs `{1to16}` appears.
