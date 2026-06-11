# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax.s`
Purpose: broad Intel-syntax parser/canonicalization coverage for `llvm-mc`, including address-expression folding, symbol arithmetic, size keywords, alias mnemonics, FPU stack forms, string ops, segment overrides, EVEX/AVX forms, and expected warnings on size-only string operands. Important symbols/config: `.set number, 8`, labels like `_foo/_test/_nop_label`, `CHECK` plus `CHECK-STDERR`, and `-x86-asm-syntax=intel --output-asm-variant=0`; dependencies are `llvm-mc` and `FileCheck`. Integration role: this is the high-entropy regression net for Intel parser behavior and AT&T pretty-print normalization; main risks are precedence bugs in bracket expressions, wrong size inference, alias drift (`setc/setnae`, `cmov*`, `ret/lret`, FPU ops), and diagnostic text changes for string instructions.
