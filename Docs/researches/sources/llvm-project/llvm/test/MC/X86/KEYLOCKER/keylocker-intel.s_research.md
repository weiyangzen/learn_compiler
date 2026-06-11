# Research: sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/keylocker-intel.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/keylocker-intel.s`
- Purpose: Intel-syntax mirror of the 32-bit Key Locker encoding tests.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1` ensures parsing and pretty-printing use Intel syntax.
- Important symbols/patterns: instruction set matches the AT&T file; operand order is Intel-style and memory operands use bracket syntax like `[esp + 8*esi + 268435456]`.
- Dependencies: same encoder path as the AT&T test, plus Intel-syntax parser/printer paths.
- Integration role: ensures syntax frontend differences do not alter encoding for Key Locker instructions.
- Risks: parser-only bugs can appear here even when AT&T tests pass, especially around scaled addresses and single-operand wide forms.
- Study notes: compare one-to-one with `keylocker-att.s` to learn LLVM’s syntax transformation rules without changing opcode expectations.
