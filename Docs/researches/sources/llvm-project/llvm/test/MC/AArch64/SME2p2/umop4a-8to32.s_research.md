# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-8to32.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-8to32.s`
Positive test for the byte-source `umop4a za?.s, ... .b` encodings under `+sme-mop4`, again checking assembly, disassembly, object round-trip, and unknown decoding without the feature. The chosen operands hit low/high ZA rows and both source-list combinations, making this a compact map of the byte-form opcode bits and a guard against canonical-print regressions.
