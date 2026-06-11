# Research: sources/llvm-project/llvm/test/MC/Xtensa/Core/invalid.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Core/invalid.s`
This is the core Xtensa negative suite. It validates immediate ranges, special encoded-immediate domains, operand counts, bad mnemonics, invalid register names/types, wrong operand order, bad special-register names, and malformed branch/call operands. Integration role is the Xtensa parser/validator equivalent of `x86_errors.s`: it defines what must be rejected and where diagnostics land. Risk is that many errors are backend-specific range rules, so implementation changes can silently loosen validation if this file is not kept comprehensive.
