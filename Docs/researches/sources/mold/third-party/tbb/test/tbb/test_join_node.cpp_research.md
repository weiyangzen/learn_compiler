# Research: sources/mold/third-party/tbb/test/tbb/test_join_node.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_join_node.cpp`
- Purpose: main runtime test driver for `join_node` queueing/reserving/tag_matching behavior, tagged-buffer internals, recirculating-tag scenarios, multiple-predecessor edge removal, and per-port reservation.
- Important symbols/configuration: depends heavily on helpers from `test_join_node.h`; `recirc_output_func_body`, `tag_recirculation_test`, `generate_recirc_test`; explicit `TEST_CASE`s for tagged buffers, main policy runs, predecessor-removal regression, and `reserve/release` on reserving ports.
- Dependencies: `test_join_node.h` and `common/test_join_node_multiple_predecessors.h`.
- Integration role: orchestrates the reusable join-node test machinery and adds top-level regression cases not embedded in the helper header.
- Risks: behavior is spread across header templates and this driver; recirculation tests rely on custom feedback loops and global counters, so failures can be nonlocal.
- Study notes: read this together with `test_join_node.h`; the visible top-level cases are mostly policy selection and targeted regressions.
