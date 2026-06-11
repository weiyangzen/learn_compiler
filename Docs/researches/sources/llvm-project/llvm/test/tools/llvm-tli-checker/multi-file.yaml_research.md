# Research: sources/llvm-project/llvm/test/tools/llvm-tli-checker/multi-file.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-tli-checker/multi-file.yaml`
Purpose: tests multi-input handling in `llvm-tli-checker` across direct file lists, `--libdir`, response files, and archives, plus per-input summaries with `--separate`. Important symbols are `abs` and `calloc` as TLI-known/available, and `_ZdaPvj` as SDK-only. Dependencies are `yaml2obj`, `llvm-ar`, CLI path expansion, response-file parsing, and archive iteration. Integration role is I/O and reporting coverage more than symbol semantics; risk is output-count brittleness and archive-summary behavior changes.
