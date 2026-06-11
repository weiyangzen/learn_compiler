# Research: sources/llvm-project/llvm/test/CodeGen/MLRegAlloc/Inputs/interactive_main.py

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/MLRegAlloc/Inputs/interactive_main.py`
- Purpose: tiny interactive advisor harness for ML register allocation tests.
- Key symbols/config: nested `Advisor` class, `advice()` scanning `tensor_values` for a `mask` feature, and `interactive_host.run_interactive`.
- Dependencies/integration: depends on local `log_reader` and `interactive_host`; intended as a simple deterministic advisor.
- Risks/study notes: returns the first legal register or `-1` for invalid/no choice, so it is best understood as a debugging/reference advisor, not a policy model.
