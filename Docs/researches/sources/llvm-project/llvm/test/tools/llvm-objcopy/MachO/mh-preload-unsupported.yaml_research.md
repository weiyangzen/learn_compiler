# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/mh-preload-unsupported.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/mh-preload-unsupported.yaml`
- Purpose: Negative test asserting `llvm-objcopy` rejects `MH_PRELOAD` Mach-O files. The fixture is intentionally minimal: header only, `filetype: 0x5`.
- Dependencies/integration/risk/study notes: The expected failure text is the real contract: “`MH_PRELOAD files are not supported`”. Good study note for explicit unsupported-format handling rather than accidental acceptance.
