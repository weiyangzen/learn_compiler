# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/MachO/stabs-sorted.yaml

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/MachO/stabs-sorted.yaml`
- Purpose/integration: Mach-O symbol sorting test, especially with stabs/debug symbols, plus CLI validation for `--sort-symbols`.
- Key/risk/study: it checks invalid keys (`foo`, empty token) error out, then verifies stable ordering for `type,name`, `name,type`, and `type` only across `Section` and several `SymDebugTable` types; the YAML fixture mixes ordinary section symbols and stabs records to stress the sort comparator.
