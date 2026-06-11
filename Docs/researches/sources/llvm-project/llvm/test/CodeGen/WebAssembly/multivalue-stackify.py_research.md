# Research: sources/llvm-project/llvm/test/CodeGen/WebAssembly/multivalue-stackify.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/WebAssembly/multivalue-stackify.py`
Exhaustive generator for small SSA programs intended to stress Wasm multivalue register stackification. Core logic enumerates use/def patterns (`possible_ops`, `generate_programs`), filters them with heuristics (`has_unused_op`, `has_multivalue_use`, `has_mvp_use`, `is_interesting`), and prints synthetic IR functions plus declarations; integration is with `update_llc_test_checks.py`. Risk is that the heuristics intentionally under-sample the search space, so coverage is curated rather than complete.
