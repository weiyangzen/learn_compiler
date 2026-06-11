# Research: sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/parallel_preorder.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/parallel_preorder.cpp`
- Purpose: Implements the actual parallel preorder traversal using `oneapi::tbb::parallel_for_each`.
- Key symbols: `Body::operator()(Cell*, feeder<Cell*>&)` updates a cell, resets `ref_count`, decrements successors, and feeds newly ready successors.
- Dependencies/integration: Requires `Graph::get_root_set()` to have initialized `successor` lists and `ref_count` values.
- Risks/study notes: Correctness relies on atomic decrement of successor `ref_count` as the readiness test; comments explicitly note possible false positives from race-detection tools.
