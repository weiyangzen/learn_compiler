# Research: sources/mold/third-party/tbb/test/conformance/conformance_join_node.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_join_node.cpp`
- Purpose: conformance tests for `join_node` across queueing, reserving, key-matching, and tag-matching policies, plus inheritance, copy construction, `input_ports()` typing, CTAD, and `std::invoke` behavior for key extractors.
- Important symbols/config: `my_input_tuple = std::tuple<int, float, input_msg>`; custom `get_values` handles tuple extraction; `MyHash` supplies `hash`/`equal` for `key_matching`; invoke tests use `test_invoke::SmartID` with member function/object key extractors.
- Dependencies/integration: uses shared flowgraph harness plus `common/test_invoke.h`; integrates with other nodes (`function_node`, `continue_node`, `write_once_node`) to test tuple formation and downstream consumption.
- Risks/study notes: queueing-policy assertions depend on FIFO order across independent input ports and on whether a successor accepts tuples; key/tag matching tests only verify successful matching, not collision or unmatched retention beyond the visible scenarios.
