# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/load-commands.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/load-commands.yaml`
- Purpose: Minimal Mach-O YAML fixture containing only `LC_LINKER_OPTION`, then a byte-for-byte copy test. It isolates generic load-command copy behavior for a command with payload bytes.
- Dependencies/integration/risk/study notes: Important configuration is `count: 1` and `PayloadBytes`. Useful to study how yaml2obj expresses opaque Mach-O command payloads and how objcopy should treat them losslessly.
