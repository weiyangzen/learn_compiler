# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/cmpxchg.py

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/cmpxchg.py`
- Purpose: manual generator for NVPTX `cmpxchg` tests across sizes, orderings, scopes, address spaces, and SM/PTX versions.
- Key symbols/config: `cmpxchg_func`, `cmpxchg_func_no_scope`, `TESTS`, ordering/scope/address-space sets, and three-slice generation logic.
- Dependencies/integration: Python stdlib; writes `cmpxchg-sm*.ll`.
- Risks/study notes: like `atomicrmw.py`, coverage is intentionally sliced to control test size; scope/address-space combinations are sampled rather than fully expanded.
