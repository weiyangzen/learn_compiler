# Research: sources/mold/third-party/tbb/examples/CMakeLists.txt

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/CMakeLists.txt`
Top-level examples driver that defines aggregate `build_examples`, `run_examples`, and `light_test_examples`, then adds many example subdirectories through `tbb_add_example`. It conditionally includes `graph/cholesky` only if three MKL libraries are found. Risk is simple env-based MKL discovery and lack of deeper validation of optional dependencies.
