# Research: sources/llvm-project/llvm/utils/lit/lit/llvm/subst.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/llvm/subst.py`
Implements LLVM tool substitution resolution. `FindTool` resolves tools from params or PATH and adds a verifier flag to `llc` in one special case; `ToolSubst` builds regex-safe command substitutions with configurable unresolved behavior (`warn`, `fatal`, `break`, `ignore`). Integration role: consumed heavily by `LLVMConfig.add_tool_substitutions()`. Risk: regex extraction assumptions are strict and easy to misuse for nonstandard patterns.
