# Research: sources/mold/third-party/tbb/examples/graph/logic_sim/two_bit_adder.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/graph/logic_sim/two_bit_adder.hpp`
Purpose: 2-bit ripple-carry adder composite exposing 5 inputs and 3 outputs. Important symbols: `two_adders` vector of two `one_bit_adder` instances, `make_connections()` linking first carry-out to second carry-in, `set_up_composite()` exporting bitwise ports and final carry. Dependencies/integration: depends on `one_bit_adder.hpp`; selected by `test_all.cpp` under `USE_TWO_BIT_FULL_ADDER`. Risks/study notes: same copy/vector semantics concern as other composite examples; port ordering is positional rather than strongly typed, so miswiring is easy if `P::*` indices drift.
