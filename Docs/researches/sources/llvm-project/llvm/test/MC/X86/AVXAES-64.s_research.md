# Research: sources/llvm-project/llvm/test/MC/X86/AVXAES-64.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AVXAES-64.s`
- Purpose: 64-bit companion test for AVX AES encoding.
- Important symbols/config: Uses `-triple x86_64-unknown-unknown`; exercises low and high XMM registers (`%xmm6`, `%xmm15`) to force REX/VEX extension bits.
- Dependencies: Same MC/FileCheck pipeline, plus correct x86-64 addressing and register-extension handling.
- Integration role: Confirms VEX prefix fields for extended registers and 64-bit addressing forms: RIP-less absolute disp32, base, base+index, disp8 `64`, disp8 `-64`, register-only.
- Risks: Still assembler-encoding only; no invalid-form tests. Immediate coverage for `vaeskeygenassist` remains a single value.
- Study notes: Useful for seeing how high-register use changes the first VEX bytes (`0x62/0x42/0x63/0x43` patterns).
