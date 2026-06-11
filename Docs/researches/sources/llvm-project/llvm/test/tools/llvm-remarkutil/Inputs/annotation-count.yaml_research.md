# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/Inputs/annotation-count.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/Inputs/annotation-count.yaml`
Purpose: Same annotation-summary fixture without debug locations.

Important symbols/configuration: Three `!Analysis` remarks with `Pass: annotation-remarks`, `Name: AnnotationSummary`, `Function: func1..func3`, and `count` args `1..3`.

Dependencies: LLVM remark YAML schema.

Integration role: Baseline for count logic independent of file/line grouping.

Risks: Same string-encoded counts; no debug loc means tools must fall back to function/pass/name fields only.

Study notes: Useful for isolating count behavior from location behavior.
