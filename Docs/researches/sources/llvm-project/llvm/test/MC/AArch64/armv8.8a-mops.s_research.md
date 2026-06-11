# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-mops.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-mops.s`
Massive positive/disassembly/re-encoding test for FEAT_MOPS copy/set instruction families, including all suffix variants and MTE-tagged `setg*` forms. It checks assembly under `+mops,+mte`, disassembly back from object code, fallback `<unknown>` output when features are disabled in `llvm-objdump`, and explicit feature requirements for both `mops` and `mte`. Study note: this file is effectively the opcode inventory for MOPS, so it is high-value but expensive to update.
