# Research: sources/llvm-project/llvm/test/MC/X86/avx512fp16-intel.s

Source group: `group-006979-55d1dfdfdab9`
Grouped report: `Docs/researches/groups/group-006979-55d1dfdfdab9_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512fp16-intel.s`
Purpose: MC-layer regression test for AVX-512 FP16 Intel-syntax assembly on `i686-unknown-unknown`. It verifies that `llvm-mc` accepts the spelled mnemonics/operands and emits exact encodings, while also checking normalized pretty-printed Intel syntax via `--output-asm-variant=1`.

Important symbols/configuration:
- `// RUN: llvm-mc ... -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding %s | FileCheck %s`
- Repeated `// CHECK:` pairs assert both printed instruction form and byte encoding.
- Coverage spans scalar, vector, masked, zero-masked, broadcast, SAE/rounding, memory, register, and immediate forms.
- Instruction families visible here include moves (`vmovsh`, `vmovw`), arithmetic (`vadd*`, `vsub*`, `vmul*`, `vdiv*`, `vmax*`, `vmin*`), compares/classification (`vcmp*`, `vcomish`, `vucomish`, `vfpclass*`), conversions (`vcvt*`, `vcvtt*`), exponent/mantissa/reduction/rounding (`vgetexp*`, `vgetmant*`, `vreduce*`, `vrndscale*`), reciprocal/sqrt/scale (`vrcp*`, `vrsqrt*`, `vsqrt*`, `vscalef*`), and fused/complex FMA forms (`vfmadd*`, `vfmsub*`, `vfnm*`, `vfcmaddc*`, `vfmulc*`).

Dependencies/integration role:
- Depends on LLVM X86 MC assembler/parser, EVEX encoder, and text printer behavior.
- Uses FileCheck as the oracle for exact bytes and rendered syntax.
- Acts as a broad “feature bring-up/regression fence” for AVX512-FP16 Intel syntax, especially around operand permutations and EVEX modifier bits.

Risks:
- Extremely broad but purely positive coverage; no invalid-syntax or diagnostic cases are exercised here.
- Monolithic layout is brittle: mnemonic renames or printer formatting changes can trigger many failures at once.
- Exact-byte checks catch encoder regressions well, but they do not explain *why* a failure occurred.
- Coverage is heavily 32-bit-addressing oriented (`ecx/edx/esp/esi`, signed displacement edges, broadcasts like `{1to32}`), so other addressing modes are outside the visible scope.

Study notes:
- The displacement choices (`254`, `508`, `1016`, `2032`, `4064`, `8128`, negative counterparts) are good clues that the test is probing EVEX compressed-displacement scaling by element/vector width.
- Masking and `{z}` are used systematically to prove EVEX opmask/zeroing encodings.
- SAE/rounding variants are mixed into scalar and vector ops, so this file is also validating decorator parsing/placement, not just opcode selection.
