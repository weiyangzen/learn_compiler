# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/debug-gen-asm.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/debug-gen-asm.s`
Purpose: tests debug-only assembly preview/print modes for generated snippets. Important bits: `--debug-only=preview-gen-assembly` truncation with “more instructions”, `--debug-only=print-gen-assembly` full emission, and final `ret`. Dependencies/integration: exercises exegesis debug logging rather than benchmark output schema. Risks/study notes: tied to debug log format and instruction-count summarization.
