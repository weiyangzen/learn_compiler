# Research: sources/llvm-project/llvm/test/MC/X86/apx/adx-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/adx-intel.s`
- Purpose: Intel-syntax companion to `adx-att.s`, ensuring the same APX ADX instructions assemble correctly under `-x86-asm-syntax=intel`.
- Important details: checks `adcx`/`adox` register and memory forms, including 3-operand APX forms and explicit `dword ptr`/`qword ptr` typing; output is normalized through `-output-asm-variant=1`.
- Integration/risk/study notes: mostly a syntax-front-end parity test; the main study point is Intel operand order reversal versus AT&T while preserving identical encodings.
