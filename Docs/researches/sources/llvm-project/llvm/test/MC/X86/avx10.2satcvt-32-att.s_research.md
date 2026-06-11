# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-32-att.s

Source group: `group-006971-c89b096ea2bc`
Grouped report: `Docs/researches/groups/group-006971-c89b096ea2bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-32-att.s`
Purpose: 32-bit AT&T syntax encoding test for AVX10.2 saturating conversion instructions targeting integer byte results.

Important symbols/configuration:
- Covers four conversion families and their truncating variants: `vcvt*2ibs/iubs` and `vcvtt*2ibs/iubs` for `bf16`, `ph`, and `ps`.
- Tests `xmm`/`ymm`/`zmm`, `{%k7}`, `{z}`, memory operands, broadcasts, and rounding controls visible on non-truncating `ph/ps` zmm forms (`{rn-sae}`, `{rz-sae}`) and truncating `{sae}` forms.
- Uses opcodes `0x69/0x6b` for non-truncating signed/unsigned-saturating forms and `0x68/0x6a` for truncating forms.

Dependencies/integration:
- Depends on i386 addressing support in LLVM MC plus EVEX encoding for masking, zeroing, broadcasts, and SAE/rounding bits.
- Verifies that AVX10.2 instruction definitions work correctly without 64-bit-only registers or addressing features.

Risks:
- No negative checks for forbidden rounding on widths other than the tested zmm cases.
- Coverage is broad but repetitive; omissions are hard to spot in review.
- Only byte-encoding behavior is checked, not the saturation semantics implied by the mnemonics.

Study notes:
- Broadcast factors again reveal source element width: BF16/PH use `{1to8,16,32}` while PS uses `{1to4,8,16}`.
- The 32-bit address forms intentionally stress SIB encoding with `(%esp,%esi,8)`, indexed displacements, and compressed-disp limits.
- The `ibs` vs `iubs` split is the visible signed/unsigned destination-byte distinction in mnemonic form.
