# Research: sources/llvm-project/llvm/test/MC/WebAssembly/lit.local.cfg

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/lit.local.cfg`
Purpose: local lit gating for this directory. It depends on `config.root.targets` and marks the suite unsupported when `"WebAssembly"` is absent, integrating these tests with LLVM’s target-enabled test selection. Risk: tiny but global for the directory. Study note: this explains why the WebAssembly MC tests are skipped on builds without the backend.
