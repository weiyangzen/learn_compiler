# Research: sources/mold/third-party/tbb/examples/graph/logic_sim/basics.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/graph/logic_sim/basics.hpp`
Purpose: core logic-simulation primitives built on oneTBB flow graph: `signal_t`, generic `gate<N>` wrappers, input devices (`steady_signal`, `pulse`, `push_button`, `toggle`), logic gates, and output devices (`led`, `digit`). Important symbols: `gate<1..4>` specialize `composite_node` wiring from `indexer_node` into `multifunction_node`; gate bodies cache prior state and only emit on change; `pulse::clock_body` drives `input_node` with timed toggles; `digit` packs 4 signal bits into a hex value. Dependencies/integration: uses `oneapi::tbb::flow_graph`, `tick_count`, and platform sleep APIs; this header is the base layer for `one_bit_adder`, larger adders, and latch tests. Risks/study notes: several gate bodies allocate `signal_t* ports` with `new` and never free them; `led_body` sets `touched = false` after updating, so change suppression appears broken; `xor_gate` parity logic is hard to reason about and worth tracing with undefined inputs; copy/assignment often ignore internal node state by design.
