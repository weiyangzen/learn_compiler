# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-16to32.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-16to32.s`
Positive MC test for `umop4a` with `za?.s` destinations and `.h` sources under `-mattr=+sme-mop4`; `CHECK-INST/CHECK-ENCODING/CHECK-ERROR/CHECK-UNKNOWN` lock mnemonic text, exact bytes, feature gating, and fallback `<unknown>` disassembly. The operand sweep covers single-register and 2-register-list forms on both source operands, so it documents which encoding bits switch list-vs-single and high-register bank selection; risk is parser/disassembler drift around canonical list printing.
