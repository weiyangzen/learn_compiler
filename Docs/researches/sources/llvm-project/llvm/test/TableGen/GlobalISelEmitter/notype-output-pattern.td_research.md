# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/notype-output-pattern.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/notype-output-pattern.td`
Purpose: covers an output pattern where an inner output lacks an explicit type annotation. Important symbols are `SELECT_I4`, `LI`, and the `Pat` expanding `G_ANYEXT` to a select-of-two-constants; dependencies are the same GlobalISel test includes. Integration role: asserts the match table is still generated and type/regbank checks are attached to the root, not blocked by the untyped nested output expression. Risk/study note: the test mainly guards against emitter crashes or skipped emission in mixed typed/untyped output DAGs.
