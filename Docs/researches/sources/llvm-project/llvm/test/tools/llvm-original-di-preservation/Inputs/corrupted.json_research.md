# Research: sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/corrupted.json

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/corrupted.json`
Purpose: intentionally corrupted line-delimited JSON input for original debug-info preservation tooling. Important content includes malformed/truncated JSON, missing required fields (`bad-field`, `bad-bug`), mixed action records (`drop`, `not-generate`), and inconsistent metadata. Integration role is parser/validator negative testing; risk is that error handling may be nondeterministic if the parser stops at the first hard failure.
