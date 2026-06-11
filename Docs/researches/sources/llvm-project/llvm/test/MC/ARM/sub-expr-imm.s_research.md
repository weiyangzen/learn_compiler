# Research: sources/llvm-project/llvm/test/MC/ARM/sub-expr-imm.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/sub-expr-imm.s`
Object/disassembly test showing immediate arithmetic with label differences is folded consistently whether written symbolically or numerically. The core example is `sub r10,r3,#(AES_encrypt-AES_Te)` matching `#(6*11*4)`, and corresponding `.word` constants matching. This protects expression evaluation consistency between code and data emission.
