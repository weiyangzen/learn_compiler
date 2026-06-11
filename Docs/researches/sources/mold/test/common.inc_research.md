# Research: sources/mold/test/common.inc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/common.inc`
Shared shell harness for all tests. It normalizes `MACHINE`, selects native vs cross tools/QEMU, sets `tlsdesc_opt`, defines helpers like `skip`, `not`, `supports_ifunc`, `supports_tlsdesc`, and establishes strict `ERR/EXIT` traps. Integration-wise this is the real test framework contract; risk is environment assumptions (tool names, `/usr/$TRIPLE`, QEMU naming) affecting apparent test failures.
