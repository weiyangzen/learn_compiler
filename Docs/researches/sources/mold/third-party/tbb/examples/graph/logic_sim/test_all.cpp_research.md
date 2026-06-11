# Research: sources/mold/third-party/tbb/examples/graph/logic_sim/test_all.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/graph/logic_sim/test_all.cpp`
Purpose: executable test/demo driver for logic-sim components, timing runs over thread-count ranges and asserting correctness of gate/adders/latch behavior. Important symbols/config: `USE_TWO_BIT_FULL_ADDER 1` selects `two_bit_adder.hpp`; CLI flags `verbose` and `silent`; repeated scoped blocks build graphs, wire nodes with `make_edge`, drive inputs, `wait_for_all()`, and assert outputs. Dependencies/integration: uses oneTBB `global_control`, common CLI/timing utilities, and headers from the logic-sim example set including `D_latch.hpp` not shown here. Risks/study notes: coverage is example-oriented, not exhaustive; correctness depends on stateful node behavior across reused single `graph g`; compile-time macro changes ABI of port constants and selected adder implementation.
