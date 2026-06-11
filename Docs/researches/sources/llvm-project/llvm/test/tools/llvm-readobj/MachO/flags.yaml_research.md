# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/MachO/flags.yaml

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/MachO/flags.yaml`
- Purpose/integration: Mach-O symbol flag dump regression.
- Key/risk/study: the single symbol `_foo` has `n_desc = 296`, which should decode into `NoDeadStrip`, `SymbolResolver`, and `ThumbDef`; this isolates `n_desc` flag interpretation from broader symbol-table complexity.
