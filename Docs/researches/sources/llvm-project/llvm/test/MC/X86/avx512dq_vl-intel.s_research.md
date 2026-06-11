# Research: sources/llvm-project/llvm/test/MC/X86/avx512dq_vl-intel.s

Source group: `group-006977-043ab3472841`
Grouped report: `Docs/researches/groups/group-006977-043ab3472841_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512dq_vl-intel.s`
Purpose: Intel-syntax companion to the AT&T test. It validates the same MC encoding surface through `llvm-mc -x86-asm-syntax=intel -output-asm-variant=1`, ensuring Intel parsing and printed spelling match the expected bytes.

Important symbols/configuration:
- `# RUN:` switches parser/printer mode to Intel syntax and still checks exact encodings.
- `# CHECK:` confirms Intel-style operand order and memory spelling such as `qword ptr [rcx + 128]`, `xmmword ptr [rcx]`, `ymmword ptr [rcx]`, and broadcast decorators like `{1to2}`, `{1to4}`, `{1to8}`.
- Covered instruction families here are a focused subset: `vcvtps2qq`, `vcvttps2qq`, `vcvtps2uqq`, `vcvttps2uqq`, `vfpclasspd`, and `vfpclassps`.
- Mask and zeroing variants are exercised with Intel notation (`xmm2 {k2} {z}`), plus a 32-bit addressing form `[ecx + 128]` that checks the address-size override prefix.

Dependencies:
- Same core dependencies as the AT&T file: X86 `llvm-mc`, `FileCheck`, and LLVM’s AVX-512DQ/VL EVEX encoding logic.

Integration role:
- Confirms syntax-mode parity: the same underlying encodings must remain reachable and printable in Intel syntax.
- Serves as a guard against regressions in Intel operand formatting, memory-size annotation, and masked/broadcast syntax acceptance.

Risks:
- This file is narrower than the AT&T version, so many instruction families rely on the other test for broader coverage.
- Because output formatting is part of the contract here, even benign printer changes can cause churn.
- Like the AT&T test, it checks syntax and bytes, not execution semantics.

Study notes:
- Compare this file against the AT&T companion to understand LLVM’s syntax-layer differences while keeping the same EVEX bytes.
- The final `[ecx + 128]` case is especially useful for spotting prefix-generation regressions independent of opcode logic.
