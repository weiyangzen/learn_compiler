# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2convert-32-att.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2convert-32-att.s`
- Purpose: large 32-bit AT&T-syntax regression suite for AVX10.2 FP8/BF8/HF8/PH conversion instructions and their encoding variants.
- Important configuration: `-triple i386 --show-encoding`; the file stresses EVEX features heavily: masks, zeroing, broadcast, SAE-style rounding controls (`{rn-sae}`, `{rz-sae}`), and multiple vector widths.
- Important symbols/instruction families: `vcvt2ps2phx`, `vcvtbiasph2bf8`, `vcvtbiasph2bf8s`, `vcvtbiasph2hf8`, `vcvtbiasph2hf8s`, `vcvthf82ph`, `vcvt2ph2bf8`, `vcvt2ph2bf8s`, `vcvt2ph2hf8`, `vcvt2ph2hf8s`, `vcvtph2bf8`, `vcvtph2bf8s`, `vcvtph2hf8`, `vcvtph2hf8s`, plus width-specific aliases like `...x`, `...y`.
- Coverage pattern: register/register forms across XMM/YMM/ZMM, masked and zero-masked forms, rounding-control forms where legal, memory-source forms with broadcast counts (`{1to4}` through `{1to32}`), and displacement thresholds matched to vector width.
- Dependencies/integration role: this is a key MC-layer conformance test for newly added AVX10.2 conversion mnemonics, operand typing rules, and EVEX control-bit layout. It exercises both mnemonic aliases and operand-width-sensitive opcode reuse.
- Risks/study notes: extremely repetitive and therefore prone to maintenance drift, but that repetition is intentional because many bugs in this space are one-bit width/mask/broadcast mistakes. The suite is positive-only and does not verify semantic aliasing or invalid-form rejection; it mainly protects exact parser-to-encoding behavior.
