# Research: sources/llvm-project/llvm/utils/demangle_tree.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/demangle_tree.py`
Purpose: Walks a directory tree of object files, runs `llvm-objdump -t -demangle` on each, and reports demangling failures/crashes at directory and whole-run granularity. Important pieces are `parse_line`, `process_file`, `MapContext`, batching via `multiprocessing.Pool`, and per-directory aggregation in `process_one_chunk`; integration is as a stress-test tool for the demangler over large corpora. Risks: hard-coded pool size `48`, parsing assumes `?name(demangled)`-style output, and the summary divides by symbol count, which can fail if no symbols were seen.
