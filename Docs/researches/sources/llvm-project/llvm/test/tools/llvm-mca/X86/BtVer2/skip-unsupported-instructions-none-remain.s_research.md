# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/skip-unsupported-instructions-none-remain.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/skip-unsupported-instructions-none-remain.s`
- Purpose: negative test for the case where skipping unsupported instructions removes the entire input stream.
- Important configuration: default run must error on unsupported `bzhi`; `-skip-unsupported-instructions=lack-sched` must emit a warning, print the skipped canonical instruction `bzhil`, and then fail with `error: no assembly instructions found.`
- Dependencies and integration: exercises frontend validation and diagnostic paths in `llvm-mca`, not scheduler numbers.
- Risks: exact wording and pretty-printed mnemonic spelling are part of the contract here, so diagnostic churn will break the test.
- Study notes: this file closes an edge case that the broader skip-mode tests do not cover: “skip succeeded, but nothing analyzable remains.”
