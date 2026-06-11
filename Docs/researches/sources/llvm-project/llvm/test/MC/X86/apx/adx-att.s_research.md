# Research: sources/llvm-project/llvm/test/MC/X86/apx/adx-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/adx-att.s`
- Purpose: AT&T-syntax encoding test for APX forms of ADX instructions `adcx*` and `adox*`.
- Important details: runs positive x86_64 assembly and negative i386 assembly with exact `ERROR-COUNT-16`; covers 2-operand and APX 3-operand register/memory forms, including extended registers `%r16`..`%r18`, with exact EVEX byte sequences.
- Integration/risk/study notes: validates parser + encoder acceptance of APX-expanded ADX, especially new destination register encodings and the i386 gating; if operand order or EVEX map bits change, these exact encodings break first.
