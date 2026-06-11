# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/out_of_order_linkedit.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/out_of_order_linkedit.yaml`
Purpose: verify Mach-O linkedit payloads can be emitted and recovered even when `rebase_off` and `bind_off` are not sorted by file offset. Important symbols are `RebaseOpcodes`, `BindOpcodes`, and `LC_DYLD_INFO_ONLY` offsets intentionally out of order. Risk: code assuming monotonically increasing linkedit regions.
