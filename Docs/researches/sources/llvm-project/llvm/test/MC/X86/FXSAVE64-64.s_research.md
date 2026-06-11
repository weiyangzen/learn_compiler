# Research: sources/llvm-project/llvm/test/MC/X86/FXSAVE64-64.s

Source group: `group-006953-8ca9a201aa5f`
Grouped report: `Docs/researches/groups/group-006953-8ca9a201aa5f_research.md`

## `sources/llvm-project/llvm/test/MC/X86/FXSAVE64-64.s`
Purpose: verifies the explicit `fxsave64`/`fxrstor64` mnemonics in x86-64 mode.

Important symbols/configuration: `-triple x86_64-unknown-unknown`. Every checked encoding adds `0x48` before `0x0f,0xae,...`, exercising the `REX.W`-selected variant of the state-save/state-restore instructions. Addressing coverage mirrors the non-`64` test file.

Dependencies: LLVM MC handling of mnemonic aliases/variants, `REX.W` emission, and standard X86 memory operand encoding.

Integration role: guards the assembler’s distinction between ordinary FXSAVE/FXRSTOR and the explicit 64-bit save-area forms, which is directly binary-interface relevant.

Risks: the semantic difference is encoded almost entirely by one prefix byte, so regressions are easy to miss without byte-level tests like this.

Study notes: treat this as a differential test against `FXSAVE-64.s`; the main learning point is when LLVM chooses to materialize `REX.W` for these mnemonics.
