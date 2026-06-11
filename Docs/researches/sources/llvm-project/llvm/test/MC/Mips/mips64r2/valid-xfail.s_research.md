# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r2/valid-xfail.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/valid-xfail.s`
Purpose: backlog of unimplemented-but-should-be-valid `mips64r2` instructions.
Important symbols/configuration: `XFAIL: *`; includes paired-single FP, EVA-style loads/stores, guest/TLB ops, CP0 extras, DSP-ish ops.
Dependencies/integration: implementation gap tracker for r2 feature set.
Risks: same as other XFAIL files; easy for it to rot.
Study notes: relative to base `mips64` XFAIL, this adds r2-specific system and EVA instructions.
