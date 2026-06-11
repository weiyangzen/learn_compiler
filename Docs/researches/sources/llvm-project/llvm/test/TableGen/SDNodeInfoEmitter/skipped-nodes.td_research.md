# Research: sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/skipped-nodes.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/skipped-nodes.td`
Negative/compatibility test for `-gen-sd-node-info`. Key defs are malformed `SDNode` names (`bad_name_*`), conflicting duplicates (`node_*`), and compatible duplicates (`compat_*`); it depends on `llvm/Target/Target.td` and verifies warning emission/suppression plus final generated enum/name/descriptor tables. Main risk covered is emitter drift in enum-name parsing, duplicate-description merging, and `-warn-on-skipped-nodes` behavior.
