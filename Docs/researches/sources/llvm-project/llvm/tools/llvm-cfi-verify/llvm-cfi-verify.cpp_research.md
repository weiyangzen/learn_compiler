# Research: sources/llvm-project/llvm/tools/llvm-cfi-verify/llvm-cfi-verify.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cfi-verify/llvm-cfi-verify.cpp`
- Purpose: CLI front-end for statically validating CFI protection on indirect control-flow sites in an object/binary.
- Important symbols/configuration: positional `InputFilename` and optional ignorelist; reporting toggles `PrintGraphs`, `PrintBlameContext`, `PrintBlameContextAll`, `Summarize`; `printIndirectCFInstructions()` drives analysis and summary accounting.
- Dependencies: uses `FileAnalysis`, `GraphBuilder`, DWARF symbolization (`symbolizeInlinedCode`), `SpecialCaseList` ignorelists, and LLVM command-line support.
- Integration role: initializes all MC/disassembler targets, optionally loads an ignorelist, creates `FileAnalysis`, builds a graph for every indirect instruction, classifies status via `Analysis.validateCFIProtection(Graph)`, and correlates results with debug info / ignorelist blame lines before printing totals.
- Risks and study notes: without DWARF and without `IgnoreDWARFFlag` this exits hard on failed symbolization; ignorelist matching only checks `"cfi-icall"` and `"cfi-vcall"` sections against file/function names; printing context reads source files directly from recorded paths, so stale/missing source trees degrade output quality.
