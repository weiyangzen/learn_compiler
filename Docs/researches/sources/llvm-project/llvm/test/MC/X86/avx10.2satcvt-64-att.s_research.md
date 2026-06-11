# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-64-att.s

Source group: `group-006971-c89b096ea2bc`
Grouped report: `Docs/researches/groups/group-006971-c89b096ea2bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-64-att.s`
Purpose: 64-bit AT&T syntax encoding test for the same AVX10.2 saturating-conversion families, extended to x86_64 register/addressing forms.

Important symbols/configuration:
- Covers `vcvtbf162ibs/iubs`, `vcvtph2ibs/iubs`, `vcvtps2ibs/iubs`, and all `vcvtt*` truncating counterparts.
- Exercises high-numbered vector registers (`xmm23`..`zmm23`, dest `*22`) and 64-bit base/index registers (`%r8`, `%r14`), which specifically validates EVEX register extension bits.
- Includes `{%k7}`, `{z}`, broadcasts, and zmm rounding/SAE forms exactly where visible in the prompt.

Dependencies/integration:
- Depends on x86_64-specific MC parsing/encoding paths in addition to the shared AVX10.2 EVEX machinery.
- Acts as the 64-bit coverage complement to the 32-bit satcvt tests, ensuring the same opcodes survive different addressing and register-extension conditions.

Risks:
- Still only positive coverage; no tests for invalid high-register combinations or disallowed modifiers.
- Large matrix means a spec or encoder change could require many synchronized updates.
- The file validates emitted bytes, not execution behavior or feature gating.

Study notes:
- The shift from 32-bit to 64-bit mostly changes address/register encoding stress: RIP-relative addressing and extended GPR/vector register numbers are the notable additions.
- Compressed displacement thresholds scale with vector width exactly as in the 32-bit file, so these cases double as EVEX disp8*N regression points.
