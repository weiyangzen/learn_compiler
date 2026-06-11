# Research: sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/main.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/main.cpp`
- Purpose: CLI driver that constructs a DAG, repeatedly evaluates it in parallel, and reports timing.
- Key symbols/configuration: Globals `nodes`, `traversals`, `SilentFlag`; `ParseCommandLine`; per-thread-count loop with `oneapi::tbb::global_control`.
- Dependencies/integration: Calls `ParallelPreorderTraversal(root_set)` from `parallel_preorder.cpp`; uses shared CLI utilities and TBB tick timing.
- Risks/study notes: Seeds `rand(2)` for reproducibility; graph is rebuilt once per thread-count test, then traversed repeatedly.
