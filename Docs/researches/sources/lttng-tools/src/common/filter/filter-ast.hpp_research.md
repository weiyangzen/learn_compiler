# Research: sources/lttng-tools/src/common/filter/filter-ast.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-ast.hpp`
- Purpose: declares the filter parser’s AST model and parser context. `filter_node` represents root, expressions, binary ops, and unary ops; `filter_ast` owns the root and a GC list of allocated nodes.
- Important symbols/config: `node_type`, `op_type`, `unary_op_type`, `ast_link_type`, `ast_expt_type`; `filter_parser_ctx` carries scanner, AST, allocated strings, generated IR root, and bytecode buffers. `printf_debug` is gated by global `filter_parser_debug`.
- Dependencies/integration/risks: depends on URCU lists and later stages (`ir_op`, bytecode allocs). This is the shared contract between parser, IR generation, XML printer, validation passes, and bytecode generation. Study the `expression` chaining fields carefully: `prev`, `next`, and `next_bracket` encode dotted/indexed field access and are central to later lowering.
