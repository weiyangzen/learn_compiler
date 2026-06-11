# Research: sources/llvm-project/llvm/utils/DSAclean.py

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/utils/DSAclean.py`
- Legacy Python utility that removes `%tmp...`-labeled nodes and their following line from DSA dot output files.
- Important behavior is a line-by-line regex filter: if a node label matches `"%tmp(.\w*)*"`, that line and the next line are skipped.
- Risks are substantial: Python-2-era style, shadows builtins (`input`, `output`), assumes graph formatting where the next line belongs to the removed node, and uses regexes that are fragile outside the intended DSA dot format.
