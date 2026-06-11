# Research: sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-64-intel.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-64-intel.s`
- Purpose: Intel-syntax counterpart for 64-bit BF16 VL coverage.
- Key coverage: same `xmm`/`ymm` BF16 VL matrix, with Intel memory spellings and operand ordering.
- Important configuration: Intel parser/printer on `x86_64`.
- Dependencies: X86 MC Intel syntax frontend, EVEX encoder, FileCheck.
- Integration role: final syntax-mode leg of BF16 VL regression coverage.
- Risks/study notes: strongest value is parity checking; the substantive instruction space is already defined by the AT&T twin.
