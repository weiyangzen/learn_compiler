# Research: sources/llvm-project/llvm/tools/opt-viewer/optrecord.py

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt-viewer/optrecord.py`
Purpose: core data model and parser for LLVM optimization remark YAML files.  
Important symbols/deps: `Remark` base class plus `Analysis`, `Passed`, `Missed`, `Failure`; parsing helpers `get_remarks`, `gather_results`, `find_opt_files`; depends on PyYAML, subprocess demangling, regex filtering, and `optpmap`.  
Integration/risk/study notes: this file is the semantic center of `opt-viewer`; major study points are memory reduction via interning/tuple conversion, cached demangling through a long-lived subprocess, duplicate removal via `Remark.key`, and hotness propagation into each remark.
