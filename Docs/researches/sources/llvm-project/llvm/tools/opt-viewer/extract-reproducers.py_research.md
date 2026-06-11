# Research: sources/llvm-project/llvm/tools/opt-viewer/extract-reproducers.py

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt-viewer/extract-reproducers.py`
Purpose: scans optimization remark YAML files and extracts `constraint-elimination` `Reproducer` remarks into `reproducerN.ll` files.  
Important symbols/deps: uses `optrecord.find_opt_files` and `optrecord.gather_results`; filters tuple-like remark data via positional indexes `r[1]`, `r[2]`, `r[7]`.  
Integration/risk/study notes: this script relies on the raw remark tuple layout rather than `Remark` accessors, making it tightly coupled and fragile; it also calls `sys.exit` without importing `sys`, which is a visible bug path when no files are found.
