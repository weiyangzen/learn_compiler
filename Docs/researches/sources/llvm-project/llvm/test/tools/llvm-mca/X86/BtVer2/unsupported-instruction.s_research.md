# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/unsupported-instruction.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/unsupported-instruction.s`
- Purpose: mixed positive/negative CLI test for unsupported instructions: error by default, skip-and-analyze with `lack-sched` or `any`, still error with `parse-failure`.
- Important configuration: unsupported `bzhi` first, then supported `add`; the skip path must warn and still produce a normal 100-iteration analysis plus timeline for the remaining `add`.
- Dependencies and integration: exercises instruction filtering, warning/error diagnostics, and the continuation path that feeds the reduced instruction stream into normal analysis.
- Risks: sensitive to diagnostic text and to exact timeline formatting/spacing. It also encodes the policy distinction between “lack scheduling info” and “parse failure.”
- Study notes: this pairs naturally with `simple-test.s` and `skip-unsupported-instructions-none-remain.s`: together they define the expected behavior for supported input, mixed input, and empty-after-skip input.
