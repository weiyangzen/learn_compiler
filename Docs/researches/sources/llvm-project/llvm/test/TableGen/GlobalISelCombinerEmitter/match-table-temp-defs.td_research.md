# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-temp-defs.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-temp-defs.td`
Purpose: verifies that apply-created temporary registers are marked with `RegState::Define` in emitted actions. `Test0..2` cover temp defs in root and non-root instructions. Role: protects generated MIR correctness for multi-def/new-reg apply patterns. Study note: this is a subtle but essential register-state invariant.
