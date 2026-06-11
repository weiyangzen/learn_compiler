# Research: sources/llvm-project/llvm/utils/lit/lit/builtin_commands/cat.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/builtin_commands/cat.py`
Python implementation of minimal `cat`, including `-v/--show-nonprinting` via `convertToCaretAndMNotation()`. Used by TestRunner as an out-of-process builtin for portability and to avoid external tool dependence. Risk/study note: text/binary mode handling diverges on Windows, and option support is intentionally narrow.
