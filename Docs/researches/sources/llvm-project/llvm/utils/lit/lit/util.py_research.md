# Research: sources/llvm-project/llvm/utils/lit/lit/util.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/util.py`
General utilities: bool parsing, path normalization, directory listing, tool lookup, histogram printing, subprocess execution with timeout, platform SDK helpers, process-tree killing, memoization, and cached `subprocess.run`. Important contracts are `executeCommand()`, `killProcessAndChildren()`, `abs_path_preserve_drive()`, and `pythonize_bool()`. Risk: heavy platform branching; timeout/kill behavior depends on `psutil` except on AIX/zOS.
