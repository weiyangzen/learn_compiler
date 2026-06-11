# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-snippet-alignment-page-boundary.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-snippet-alignment-page-boundary.s`
Purpose: negative parser test for non-page-aligned snippet address annotation. Important bits: `LLVM-EXEGESIS-SNIPPET-ADDRESS 65540` and expected page-size error. Dependencies/integration: same address-validation path as memory mappings, but for code placement. Risks/study notes: message text appears slightly malformed in source; that literal output is part of the test.
