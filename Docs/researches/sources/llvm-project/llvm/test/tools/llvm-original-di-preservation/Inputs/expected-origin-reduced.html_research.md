# Research: sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-origin-reduced.html

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-origin-reduced.html`
Purpose: golden HTML output for an origin-enabled debugify report, including a `<details>` block with a long origin stack trace. Important differences from the compressed version are the extra `Origin` column and stack trace payload. Integration role is verifying report generation when debug-location origins are preserved; risk is very high brittleness because absolute paths, stack-frame text, and HTML structure are embedded verbatim.
