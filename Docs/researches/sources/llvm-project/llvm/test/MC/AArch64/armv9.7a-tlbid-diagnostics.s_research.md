# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-tlbid-diagnostics.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-tlbid-diagnostics.s`
- Purpose: negative coverage for optional register operands on `TLBI` domain operations.
- Important symbols/configuration: assembled with `+tlb-rmi,+tlbiw,+rme` and again with `+tlbid,+tlb-rmi,+tlbiw,+rme`; checks that forms like `tlbi vmalle1is, x1` still error with “does not use a register”.
- Dependencies: `not llvm-mc` plus `FileCheck` prefixes separating no-`tlbid` and with-`tlbid` behavior.
- Integration role: documents that `FEAT_TLBID` does not blanket-enable register operands for all TLBI mnemonics.
- Risks/study notes: purely parser semantics; if the accepted TLBI set expands, this file will need careful updates because many similar mnemonics are enumerated manually.
