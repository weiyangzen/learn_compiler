# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2convert-64-intel.s

Source group: `group-006970-7de8ac5405e5`
Grouped report: `Docs/researches/groups/group-006970-7de8ac5405e5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2convert-64-intel.s`
- Purpose: 64-bit Intel-syntax counterpart to the AT&T file, validating the AVX10.2 conversion encodings under `x86_64`.
- Configuration: `-triple x86_64 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`. This specifically checks Intel parser/printer behavior, not just the shared encoder.
- Important instruction families: same convert set as the other convert files, covering packed, biased, scalar-expansion, and reciprocal conversion directions between `ps`, `ph`, `bf8`, and `hf8`-named forms.
- Coverage focus: `xmm22`/`ymm22`/`zmm22` destinations, `{k7}` and `{z}`, SAE controls, RIP-relative broadcasts, 64-bit addressing with extended registers, and memory tuple variants across `word`, `dword`, `qword`, `xmmword`, `ymmword`, and `zmmword`.
- Dependencies and integration role: ties together the 64-bit Intel parser with the X86 EVEX encoder and assembly printer; it is the syntax-specific guardrail for the same opcodes covered in AT&T form.
- Risks: repetitive positive checks only; semantic bugs or rejected-invalid-form regressions would not be caught here. The file also relies on exact printed mnemonic spelling, so printer changes are high impact.
- Study notes: best read side-by-side with the 64-bit AT&T file to isolate syntax differences from encoding differences; the byte streams should stay stable while operand order and textual decorations change.
