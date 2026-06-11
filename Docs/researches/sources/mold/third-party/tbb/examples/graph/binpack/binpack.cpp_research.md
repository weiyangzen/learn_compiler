# Research: sources/mold/third-party/tbb/examples/graph/binpack/binpack.cpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/graph/binpack/binpack.cpp`
Heuristic bin-packing demo built on `oneapi::tbb::flow::graph`. Important symbols are the node typedefs (`value_source`, `value_pool`, `bin_packer`, `bin_buffer`, `bin_writer`), `bin_filler`, `item_generator`, and `bin_printer`, plus globals controlling `desired_bin_capacity`, `num_bin_packers`, and `optimality`. Risks are many mutable globals and the use of a sentinel item `desired_bin_capacity + 1` plus `remove_edge()` deactivation, which makes the control flow clever but non-obvious.
