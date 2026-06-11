# Research: sources/llvm-project/llvm/test/TableGen/usevalname.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/usevalname.td`
Purpose: checks that named dag operators/operands such as `shufp:$src3` survive through multiclass expansion and pattern storage. Important symbols are `Instr`, `Reg`, `VR128`, `shufp`, and multiclass `shuffle<Reg RC>`. Risks/study notes: protects value-name preservation in generated patterns, which downstream matchers rely on for operand binding.
