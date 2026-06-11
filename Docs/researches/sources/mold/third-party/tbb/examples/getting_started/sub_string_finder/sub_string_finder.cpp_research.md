# Research: sources/mold/third-party/tbb/examples/getting_started/sub_string_finder/sub_string_finder.cpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/getting_started/sub_string_finder/sub_string_finder.cpp`
Minimal `parallel_for` tutorial over a Fibonacci-like string sequence. `SubStringFinder` computes, for each offset, the longest matching substring elsewhere in the string and stores max length/position arrays; `silent` is the only CLI option. Risk is cubic work complexity and a slightly non-intuitive length convention because it stores `k`, not `k + 1`.
