# Research: sources/llvm-project/llvm/test/TableGen/TargetInstrSpec.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/TargetInstrSpec.td`
Pattern-substitution test over multiclasses. `arith` uses nested `!foreach`, `!subst`, and placeholder defs `REGCLASS`/`INTRINSIC` to instantiate `ADDPS`/`ADDPD` patterns without duplication; local register/intrinsic scaffolding stands in for a target. It validates complex DAG/list rewriting used by real instruction families.
