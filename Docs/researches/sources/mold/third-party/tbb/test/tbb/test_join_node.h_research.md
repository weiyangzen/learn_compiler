# Research: sources/mold/third-party/tbb/test/tbb/test_join_node.h

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_join_node.h`
- Purpose: shared template-heavy test harness for `join_node`, covering queueing/reserving/tag matching, key matching, message-based key matching emulation, tagged buffer/hash-buffer internals, serial/parallel tuple generation, and recirculation helpers.
- Important symbols/configuration: large helper set including message/key wrapper types (`MyKeyFirst`, `MyMessageKeyWithoutKey`, etc.), `hash_buffer_test`, `makeJoin<N,...>`, `input_node_helper`, `serial_queue_helper`, `parallel_test`, `serial_test`, `test_input_port_policies`, and `test_main`; many globals such as `Count`, `Recirc_count`, `outputCheck`, `all_input_nodes`.
- Dependencies: public flow-graph headers plus internal types `type_to_key_function_body`, `hash_buffer`, `tbb_hash_compare`; relies on `common/checktype.h` and `common/graph_utils.h`.
- Integration role: central reusable scaffold for all join-node test translation units, including preview and key-matching variants.
- Risks: this is tightly coupled to internal TBB key-extraction/hash-buffer machinery and uses many globals/macros; compile-time and diagnostic complexity are high because policy, tuple arity, and message type are all template axes.
- Study notes: the file effectively encodes the join-node behavioral model; `test_input_port_policies` is the clearest entry point for understanding differences among reserving, queueing, and tag-matching ports.
