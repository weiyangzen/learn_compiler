# Research: sources/llvm-project/llvm/test/MC/X86/avx10_2satcvtds-64-intel.s

Source group: `group-006973-211f99829ee4`
Grouped report: `Docs/researches/groups/group-006973-211f99829ee4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10_2satcvtds-64-intel.s`
Purpose: 64-bit Intel-syntax positive encoding test for the same AVX10.2 conversion instructions, pairing with the AT&T file to verify syntax-independent encoding behavior.

Important symbols/configuration: `RUN` uses `-triple x86_64`, Intel syntax, Intel output variant, and `--show-encoding`. The file checks scalar conversions to both 32-bit (`ecx`) and 64-bit (`r9`) GPRs, plus vector conversions across `xmm`/`ymm`/`zmm` destinations and sources. It explicitly covers `{sae}`, `{k7}`, `{z}`, broadcast memory operands, `%rip`-equivalent Intel syntax `[rip]`, and displacement boundary cases.

Dependencies/integration role: validates the Intel parser/printer for x86_64, especially register-extension bits, RIP-relative addressing, and EVEX modifier handling. Together with the AT&T file, it provides redundant coverage that parser differences do not leak into encodings.

Risks: like the other positive tests, it does not check rejection paths. The file’s length makes maintenance expensive, and the signal is mostly in pattern coverage rather than each individual line. Because every check asserts exact byte arrays, any assembler-formatting or encoding refactor will create a high-churn failure surface.

Study notes: this is the cleanest reference if you want operand-order intuition, because Intel syntax keeps destination first and uses explicit `ptr` widths. Compare scalar `sd` vs `ss` memory widths and vector broadcast counts to understand how element size drives `{1toN}` forms.
