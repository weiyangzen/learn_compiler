# Research: sources/mold/third-party/tbb/test/tbb/test_sequencer_node.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_sequencer_node.cpp`
- Purpose: tests for `tbb::flow::sequencer_node`, validating reordering by sequence key, duplicate rejection, chained behavior, concepts/constraints, deduction guides, and `try_put_and_wait`.
- Important symbols:
  - `seq_inspector<T>`: default sequencer extracting `size_t(v)`.
  - `wait_try_get`: waits graph completion before `try_get`, important because sequencer delivery can depend on missing prior keys arriving.
  - `parallel_puts`, `parallel_gets`, `parallel_put_get`: concurrent harnesses. Inputs are partitioned by thread, but output must appear in sequence order.
  - `touches<T>`: checks each consumer thread sees increasing values locally and every value appears exactly once globally.
  - `test_serial`: covers predecessor rejection, duplicate put rejection, ordered retrieval from in-order and reverse-order input, chaining, and edge removal.
  - `test_parallel`: multi-thread sequencing and chained sequencer behavior.
  - C++20 concept tests validate both message type constraints and sequencer callable shape.
- Dependencies/configuration:
  - Uses flow graph, `global_control`, common test helpers, concepts helpers, and generic `test_buffering_try_put_and_wait.h`.
  - Feature gates:
    - `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`
    - `__TBB_CPP17_DEDUCTION_GUIDES_PRESENT`
    - `__TBB_CPP20_CONCEPTS_PRESENT`
    - `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT`
- Integration role: specification coverage for flow-graph sequencing semantics, positioned between queue semantics and key-based ordering.
- Risks:
  - `spin_try_get` is unbounded and can hang if the expected next sequence number never becomes available.
  - Sequencer behavior depends on unique, contiguous sequence keys in these tests; gaps or duplicates are intentionally rejected or stall retrieval.
  - `touches::validate_touches` prints missing values but leaves one strict assertion commented out, similar to `test_queue_node.cpp`.
- Study notes:
  - The serial duplicate tests establish an important contract: once a key has been accepted, a second put of the same key must fail, even after retrieval.
  - `test_deduction_guides_common` demonstrates accepted sequencer body forms: lambda, mutable lambda, free function.
  - The `try_put_and_wait` expectations are FIFO only because the sequencer function is identity over increasing integers.
