# Research: sources/llvm-project/llvm/test/MC/X86/avx512fp16vl-att.s

Source group: `group-006979-55d1dfdfdab9`
Grouped report: `Docs/researches/groups/group-006979-55d1dfdfdab9_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512fp16vl-att.s`
Purpose: AT&T-syntax MC regression test for the AVX-512 FP16 VL subset on `i686-unknown-unknown`. It focuses on XMM/YMM forms rather than the full-width ZMM-heavy matrix seen in the Intel-syntax companion file.

Important symbols/configuration:
- `// RUN: llvm-mc -triple i686-unknown-unknown --show-encoding < %s | FileCheck %s`
- Default AT&T operand order and syntax are validated directly in `CHECK` lines.
- Visible focus is VL behavior for XMM/YMM forms of arithmetic, compare, conversion, classification, exponent/mantissa helpers, reciprocal/sqrt, and fused ops.
- Broadcast counts scale with vector length: `{1to4}/{1to8}` for XMM, `{1to8}/{1to16}` for YMM depending on source element width.
- Some aliases/printer spellings are explicitly checked, e.g. `vcmpph $imm` printing as specific compare mnemonics (`vcmpeqph`, `vcmpltph`, etc.), and width-distinguishing spellings like `vcvtdq2phx`/`vcvtdq2phy`.

Dependencies/integration role:
- Depends on the same LLVM MC X86 pipeline, but specifically exercises AT&T parsing/printing and AVX512VL width selection.
- Complements the Intel file by ensuring syntax-mode parity and by checking that reduced-width encodings choose the correct EVEX vector-length/broadcast semantics.

Risks:
- Like the Intel file, it is positive-only coverage; parser rejection paths are not visible.
- The file is printer-sensitive: many checks validate canonical mnemonic aliases, so formatting or alias policy changes can create large diffs.
- It covers VL forms extensively but does not, in the visible subset, exercise scalar `sh` families as broadly as the Intel file.
- Variant spellings such as `...x`/`...y` are easy maintenance hazards because they encode printer policy as much as instruction legality.

Study notes:
- This file is useful for understanding how LLVM canonicalizes `vcmpph $imm` into named compare mnemonics.
- The AT&T memory operands plus broadcast suffixes make vector-length effects easy to read: same opcode family, different compressed-disp limits and broadcast multipliers across XMM/YMM.
- Read it as a VL-focused companion, not a duplicate: the main value is syntax-mode and width-sensitive EVEX coverage.
