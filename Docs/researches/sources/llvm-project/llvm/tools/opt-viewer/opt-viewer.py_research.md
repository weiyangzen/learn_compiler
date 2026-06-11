# Research: sources/llvm-project/llvm/tools/opt-viewer/opt-viewer.py

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt-viewer/opt-viewer.py`
Purpose: main HTML report generator for optimization remarks, rendering an index plus per-source annotated views.  
Important symbols/deps: `Context`, `SourceFileRenderer`, `IndexRenderer`, `map_remarks`, `generate_report`, `main`; depends on `optrecord`, `optpmap`, `pygments`, filesystem utilities, and inline HTML/JS generation.  
Integration/risk/study notes: rendering depends on `optrecord`’s normalized remark model and on source-file lookup via `--source-dir`; notable logic includes inlining-context reconstruction, hotness-based index sorting, and message expansion UI, while HTML is mostly string-formatted and not templated.
