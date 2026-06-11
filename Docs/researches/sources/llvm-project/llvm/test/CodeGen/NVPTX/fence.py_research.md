# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/fence.py

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/fence.py`
- Purpose: manual generator for NVPTX fence tests.
- Key symbols/config: `fence_func`, `run_statement`, `LLVM_SCOPES`, `SCOPE_LLVM_TO_PTX`, and `ORDERINGS`.
- Dependencies/integration: Python stdlib; produces `fence.ll`.
- Risks/study notes: includes cluster scope and per-SM/PTX verification, making it a compact reference for LLVM-to-PTX memory-scope mapping.
