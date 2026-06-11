# Research: sources/llvm-project/llvm/tools/opt-viewer/opt-stats.py

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt-viewer/opt-stats.py`
Purpose: prints aggregate statistics for optimization remarks, optionally including heap usage per remark via `guppy`.  
Important symbols/deps: `optrecord.gather_results`, `defaultdict`, sorting by count, optional `guppy.hpy`.  
Integration/risk/study notes: it shares the same file-discovery and parsing pipeline as the rest of `opt-viewer`; like `extract-reproducers.py`, it calls `sys.exit` without importing `sys`, so the “no files found” path is broken.
