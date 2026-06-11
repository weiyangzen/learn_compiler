# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-fixups.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-fixups.s`
Thumbv6-M `--show-encoding` test for split-constant fixup kinds on `_foo`, including GNU `#:` spelling variants. The important outputs are the fixup kinds `fixup_arm_thumb_upper_*` / `lower_*` attached to `movs`/`adds`. This is the low-level mirror of the object relocation test for Thumb 8-bit fragment expressions.
