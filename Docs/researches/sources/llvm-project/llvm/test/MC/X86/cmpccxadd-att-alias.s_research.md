# Research: sources/llvm-project/llvm/test/MC/X86/cmpccxadd-att-alias.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/cmpccxadd-att-alias.s`
Purpose: alias-normalization test for AT&T `cmpccxadd` mnemonics. Important symbols/config: alternate condition-code spellings such as `cmpnbxadd`, `cmpzxadd`, `cmpnlexadd`, `cmppexadd`, etc., all checked against canonical printed names like `cmpaexadd`, `cmpexadd`, `cmpgxadd`, `cmppxadd`. Integration role: verifies parser alias tables and canonical printer output share one encoding mapping; risk/study note: only single RIP-relative memory forms are used, so alias resolution is the main focus.
