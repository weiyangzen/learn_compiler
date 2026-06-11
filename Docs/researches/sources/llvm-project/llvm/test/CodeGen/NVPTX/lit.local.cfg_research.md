# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/lit.local.cfg

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/lit.local.cfg`
- Purpose: target-gates NVPTX codegen tests, treats `.py` as tests, and excludes manual generator scripts from discovery.
- Key symbols/config: `"NVPTX"` check, `config.suffixes.add(".py")`, and `config.excludes = ["fence.py", "cmpxchg.py", "atomicrmw.py"]`.
- Dependencies/integration: lit config for the NVPTX directory.
- Risks/study notes: exclusion list matters because some Python files are generators/manual tools while others like `ld-st-addrrspace.py` are executable tests.
