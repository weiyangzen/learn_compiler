# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/stack-keep-going.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/stack-keep-going.yaml`
Purpose: tests stack reconstruction with and without `-k` when the trace begins with an unmatched exit. Important behavior is default failure, keep-going warning, and a final `Unique Stacks: 2`, with the note that a shorter stack can still count separately from its longer prefix. Dependencies are stack builder error recovery and stack canonicalization. Integration role is robustness coverage for corrupted traces; risk is diagnostic wording and prefix-stack semantics.
