# Research: sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/origin.json

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/origin.json`
Line-delimited JSON input describing two bug records with `origin` stack traces. Important keys are `file`, `pass`, and nested `bugs` arrays holding `action`, `bb-name`, `fn-name`, `instr`, `metadata`, and multiline `origin`; the format is NDJSON, not a single JSON array. It feeds the HTML report above, and the main risk is parser code assuming one JSON document or normalized whitespace in stack traces.
