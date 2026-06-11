# Research: sources/mold/third-party/tbb/examples/graph/logic_sim/one_bit_adder.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/graph/logic_sim/one_bit_adder.hpp`
Purpose: defines port-index constants in namespace `P` and implements a 1-bit full adder from primitive gates. Important symbols: `P::CI/A0...`, `P::S0...`, conditional `P::CO`; class `one_bit_adder` contains broadcast nodes for inputs, two XORs for sum, two ANDs plus OR for carry. Dependencies/integration: includes `basics.hpp`; it is the composition unit reused by `two_bit_adder` and `four_bit_adder`. Risks/study notes: `P::CO` changes with `USE_TWO_BIT_FULL_ADDER`, so external code must compile with consistent macro settings; graph structure matches the classic full-adder formula, which makes this a good anchor when reading larger adder examples.
