# Research: sources/lttng-tools/src/common/filter/filter-visitor-xml.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-visitor-xml.cpp`
- Purpose: pretty-prints the AST as XML for debugging/inspection.
- Important symbols/config: `recursive_visit_print`, `recursive_visit_print_expression`, and `filter_visitor_print_xml`. It renders node type/operator kind and recursively prints expression chains/brackets.
- Dependencies/integration/risks: depends only on AST structure and parser context. There appears to be a likely bug in bracket printing for identifiers: it iterates `iter_node = node->u.expression.next` instead of `next_bracket`, which can misrepresent chained identifiers as bracketed expressions.
