# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-cb-offsets.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-cb-offsets.s`
Negative fixup-range test for `cbz`/`cbnz` under Thumbv7-M and Thumbv8-M.base. The layout deliberately places labels before/after wide gaps or misaligned boundaries to trigger “out of range pc-relative fixup value,” with one near-limit success case guarded by `CHECK-NOT`. This protects the special small-range branch fixup logic.
