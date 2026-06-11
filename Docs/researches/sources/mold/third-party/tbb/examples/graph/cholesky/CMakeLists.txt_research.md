# Research: sources/mold/third-party/tbb/examples/graph/cholesky/CMakeLists.txt

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/graph/cholesky/CMakeLists.txt`
Builds a Cholesky example from `init.cpp` and `cholesky.cpp`, linking against three MKL libraries plus TBB and Threads. It fails configuration only if all three MKL libraries are missing. Risk: the check is too weak for the later link step, because partially found MKL components can still let configuration succeed and then fail at link time.
