# Research: sources/llvm-project/llvm/test/MC/VE/LEA.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/LEA.s`
Address-generation test for `lea` and `lea.sl`, including immediate-only, base-only, index-only, base+index, and signed-literal indexed forms. Dependencies are address-expression parser and special `@hi/@lo` use in later symbol tests; role is important because `lea` is a core relocation carrier on VE. Study note: this file is operand-form focused, while later `sym-*.s` files test symbolic relocation flavors.
