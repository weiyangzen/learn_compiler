# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/atomicrmw.py

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/atomicrmw.py`
- Purpose: manual generator for NVPTX `atomicrmw` tests across architectures, scopes, orderings, addrspaces, datatypes, and operations.
- Key symbols/config: templates `atomicrmw_func`/`run_statement`, mappings `SCOPE_LLVM_TO_PTX` and `ADDRSPACE_NUM_TO_ADDRSPACE`, plus sliced generation strategy in `__main__`.
- Dependencies/integration: Python stdlib only; used to emit `.ll` tests, not run by lit directly.
- Risks/study notes: comments describe intentional sampling instead of full Cartesian explosion, so generated coverage is representative rather than exhaustive.
