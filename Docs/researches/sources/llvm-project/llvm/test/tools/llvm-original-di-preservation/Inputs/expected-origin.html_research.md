# Research: sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-origin.html

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-origin.html`
Golden HTML fixture for `llvm-original-di-preservation` with origin tracking enabled. It exercises three report areas: location bugs, SP bugs, and variable location bugs; the distinguishing symbol is the extra `Origin` column containing `<details><pre>` stack traces for `DbgLocOrigin`/`InstCombine` call chains. It depends on stable table captions, column order, pass names, and raw stack-trace text, so it is brittle to formatting churn, address changes, or path changes in debug builds. Study note: this is the rendered counterpart of `origin.json`, and the summary table must aggregate the two visible `LoopVectorizePass` entries.
