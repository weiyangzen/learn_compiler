# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqabs.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqabs.s`
Positive test for predicated `sqabs` on all element widths, plus `movprfx`-adjacent legal forms. It uses the standard MC/objdump harness to pin bytes, feature requirements, and disassembly spelling; study note is that this file exercises merging predicates (`p7/m`) rather than zeroing forms.
