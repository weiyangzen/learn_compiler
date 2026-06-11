# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/dead-def.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/dead-def.td`
Purpose: regression for nested destination instructions where an inner instruction has an extra output that should become a dead temp, not a copied root operand. `I1`/`I2` deliberately share an output name to catch name-based misbinding; risk is propagating the wrong def to the root or forgetting the `Dead` flag.
