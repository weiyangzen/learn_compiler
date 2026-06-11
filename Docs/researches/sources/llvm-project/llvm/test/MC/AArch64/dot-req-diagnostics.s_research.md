# Research: sources/llvm-project/llvm/test/MC/AArch64/dot-req-diagnostics.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/dot-req-diagnostics.s`
Purpose: negative coverage for `.req/.unreq` alias handling. It checks redefinition warnings, invalid vector alias syntax, alias-to-nonregister rejection, stray tokens, bad `.unreq`, and that the original alias survives a rejected redefinition; integration is register-alias parser/state management.
