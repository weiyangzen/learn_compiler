# Research: sources/mold/third-party/tbb/examples/graph/logic_sim/four_bit_adder.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/graph/logic_sim/four_bit_adder.hpp`
Purpose: ripple-carry 4-bit full adder as a `composite_node` exposing 9 inputs (`CI`, `A0..A3`, `B0..B3`) and 5 outputs (`S0..S3`, `CO`). Important symbols: `fba_base_type`, `std::vector<one_bit_adder> four_adders`, `make_connections()` chaining carry-out to next carry-in, `set_up_composite()` mapping external ports in bit order. Dependencies/integration: depends directly on `one_bit_adder.hpp` and the `P::*` port-number conventions from that stack; used by `test_all.cpp` when `USE_TWO_BIT_FULL_ADDER` is false. Risks/study notes: uses `vector` replication of `one_bit_adder(g)`, so behavior depends on copy constructor semantics of graph nodes; composite only exposes ports, not visible subnodes, so debugging is via outer graph behavior.
