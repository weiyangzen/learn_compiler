# Research: sources/llvm-project/llvm/test/MC/X86/avx512_bf16-32-att.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16-32-att.s`
- Purpose: 32-bit AT&T syntax coverage for AVX-512 BF16 base instructions.
- Key coverage: `vcvtne2ps2bf16`, `vcvtneps2bf16`, `vdpbf16ps`; register, memory, masking, zeroing, broadcast, and displacement-boundary forms.
- Important configuration: `-triple i686-unknown-unknown`; address-size details use 32-bit bases/indexes like `%esp,%esi,8`.
- Notable symbols/config: broadcast qualifiers such as `{1to16}` and displacement edge cases like `8128/-8192` and `508/-512`.
- Integration role: proves that BF16 EVEX encodings work under 32-bit addressing, not just x86_64.
- Risks/study notes: this is mostly an encoding matrix; easy to miss semantic gaps because there are no negative tests or diagnostics.
