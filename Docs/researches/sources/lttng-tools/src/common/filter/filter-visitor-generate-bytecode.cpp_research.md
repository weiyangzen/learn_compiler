# Research: sources/lttng-tools/src/common/filter/filter-visitor-generate-bytecode.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-visitor-generate-bytecode.cpp`
- Purpose: postorder-walks IR and emits runtime filter bytecode plus relocation data.
- Important symbols/config: `recursive_visit_gen_bytecode`, `visit_node_load[_expression]`, `visit_node_unary`, `visit_node_binary`, `visit_node_logical`, and `filter_visitor_bytecode_generate`. Legacy expression lowering recognizes `$ctx.*`, `$app.*`, and payload field chains and emits relocations.
- Dependencies/integration/risks: depends on bytecode helpers from `common/bytecode/bytecode.hpp`, IR shape from `filter-ir.hpp`, and parser context ownership from `filter-ast.hpp`. Logical ops implement short-circuiting via a patched skip offset. Notable risk: bytecode emission supports arithmetic ops that IR generation in this subset explicitly rejects, so the backend is broader than the current frontend. Also, relocation offsets are truncated to `uint16_t`, guarded only by `LTTNG_FILTER_MAX_LEN`.
