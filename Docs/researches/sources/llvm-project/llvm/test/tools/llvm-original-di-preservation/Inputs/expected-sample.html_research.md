# Research: sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-sample.html

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-sample.html`
Expected HTML report for a simpler sampled debugify input without origin stacks. Important fields are the location-bug table rows for `extractvalue`/`insertvalue`, the absence of `Origin`, and the summary count `8` for pass `no-name`. Integration role is a golden file for HTML emission and summary generation; risk is that visible rows and summary counts are intentionally not the same here, so tests likely cover sampling/report truncation behavior as emitted, not a one-row-per-bug invariant.
