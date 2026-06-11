# Research: sources/llvm-project/llvm/test/CodeGen/AArch64/Atomics/generate-tests.py

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/AArch64/Atomics/generate-tests.py`
- Purpose: generates AArch64 atomic CodeGen `.ll` tests instead of maintaining them manually.
- Key symbols/config: `Type`, `FPType`, `Aligned`, `AtomicOrder`, `Feature`, `FPFeature`, `all_atomicrmw/load/store/cmpxchg/fence`, `header`, and `write_lit_tests`.
- Dependencies/integration: Python stdlib only; run manually from llvm-project root to rewrite files under `llvm/test/CodeGen/AArch64/Atomics/`.
- Risks/study notes: emitted filenames and `RUN:` lines are derived from enum spellings, so renaming enums changes test paths/checks; comments note generated “unused result” cases for a specific codegen regression.
