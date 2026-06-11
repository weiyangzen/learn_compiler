# Research: sources/llvm-project/llvm/tools/opt-viewer/opt-diff.py

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt-viewer/opt-diff.py`
Purpose: computes set differences between two optimization-record collections and writes synthetic diff YAML with an `Added` marker.  
Important symbols/deps: `optrecord.find_opt_files`, `optrecord.gather_results`, PyYAML `dump_all`, and the `Remark` hash/equality semantics from `optrecord`.  
Integration/risk/study notes: correctness depends on `Remark.key`; output chunking is controlled by `--max-size`, and `r.recover_yaml_structure()` is required before YAML emission because `optrecord` stores memory-optimized tuple forms internally.
