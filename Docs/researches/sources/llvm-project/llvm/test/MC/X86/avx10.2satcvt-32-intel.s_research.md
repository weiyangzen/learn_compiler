# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-32-intel.s

Source group: `group-006971-c89b096ea2bc`
Grouped report: `Docs/researches/groups/group-006971-c89b096ea2bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-32-intel.s`
Purpose: Intel-syntax counterpart for the 32-bit AVX10.2 saturating-conversion matrix.

Important symbols/configuration:
- Mirrors the AT&T file’s instruction families, widths, masks, zeroing, broadcasts, and rounding/SAE controls.
- Validates Intel memory spelling for lane-sized operands (`xmmword/ymmword/zmmword ptr`) and scalar broadcast element sizes (`word ptr`, `dword ptr`).
- Confirms Intel syntax placement of rounding controls, e.g. `zmm2, zmm3, {rn-sae}` and truncating `..., {sae}`.

Dependencies/integration:
- Depends on LLVM’s Intel parser/printer for i386 plus the shared X86 EVEX encoder.
- Provides syntax-parity regression coverage so AVX10.2 satcvt support stays consistent across both assembly dialects.

Risks:
- Very high duplication with the AT&T file; edits must stay synchronized.
- Positive-only coverage means parser rejection rules are not asserted.
- Because the expected encodings are identical across dialects, review value is mostly in operand-order and spelling correctness.

Study notes:
- Useful as a mapping guide between AT&T source-first form and Intel destination-first form for these conversions.
- The explicit pointer sizes make it easy to see when a memory operand is a full vector load versus a broadcast-from-scalar source.
