# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_read.c

## Purpose

`isl_schedule_read.c` parses YAML-style textual schedule descriptions into `isl_schedule_tree` objects and then wraps them in `isl_schedule`. It is the deserialization path for schedule trees, supporting all schedule node kinds: context, domain, expansion, extension, filter, guard, mark, band, sequence, set, and leaf.

The file is intentionally parser-focused. It does not implement scheduling semantics; it maps recognized keys to tree constructors and insertion helpers.

## Important APIs/Data Structures

- `enum isl_schedule_key` enumerates YAML mapping keys accepted by the parser, including `child`, `schedule`, `coincident`, `permutable`, `options`, and node-specific keys.
- `key_str[]` maps schedule keys to textual names and feeds `extract_key.c`.
- `isl_stream_read_schedule_tree(s)` is the central recursive dispatcher for one subtree.
- `isl_stream_read_schedule(s)` reads a full tree and calls `isl_schedule_from_schedule_tree`.
- `isl_schedule_read_from_file(ctx, input)` creates an `isl_stream` over a `FILE *` and reads a schedule.
- The included `isl_read_from_str_templ.c` generates string-reading support for schedules.
- Node-specific readers:
  - `read_context`, `read_domain`, `read_extension`, `read_filter`, `read_guard`, and `read_mark`.
  - `read_expansion` for paired `contraction` and `expansion`.
  - `read_band` for `schedule`, `coincident`, `permutable`, `options`, and optional `child`.
  - `read_sequence` and `read_set` through `read_children`.

## Control Flow

Parsing follows a recursive mapping model:

1. `isl_stream_read_schedule_tree` reads the start of a YAML mapping.
2. It peeks at the first key and dispatches to the reader for that node type.
3. Simple unary nodes read their payload, then optionally read a `child`.
4. If a child is present, the child subtree is read first and then wrapped with the corresponding insertion helper.
5. Band nodes read a multi-union piecewise affine schedule plus optional band metadata before constructing an `isl_schedule_band`.
6. Sequence and set nodes read lists of child schedule trees.
7. End-of-mapping validation closes the subtree parse.
8. A full schedule parse wraps the resulting tree in an `isl_schedule`.

## Dependencies

- Public ISL headers: `<isl/id.h>`, `<isl/val.h>`, `<isl/schedule.h>`, and `<isl/stream.h>`.
- Internal headers: `isl_schedule_private.h` and `isl_schedule_tree.h`.
- Parser templates: `extract_key.c`, `isl_list_read_yaml_templ.c`, and `isl_read_from_str_templ.c`.
- Uses ISL string readers for `isl_set`, `isl_union_set`, `isl_union_map`, `isl_union_pw_multi_aff`, and `isl_multi_union_pw_aff`.
- Uses `isl_schedule_band` construction and metadata setters indirectly through included tree APIs and band APIs.

## Integration Points

- The parser is the input counterpart to schedule-tree printing in `isl_schedule_tree.c` and schedule-node printing in `isl_schedule_node.c`.
- It constructs only tree/schedule objects, so downstream schedule transformations operate on the same structures created by programmatic APIs.
- YAML key names form a compatibility boundary for saved schedules and tests.
- `read_band` integrates parsed coincident/permutable/options fields with AST-generation metadata stored in schedule bands.

## Risks

- Node type detection depends on the first mapping key. A mapping that starts with `child` is rejected because the parser cannot infer the node type.
- Several readers accept optional children, but `mark` requires a child and errors if none is present.
- `read_expansion` requires both `contraction` and `expansion`; missing either key is invalid.
- Duplicate keys generally replace earlier parsed values after freeing them, so malformed input may be accepted with last-value-wins behavior.
- Error paths must free partially parsed objects, including nested subtrees, maps, sets, values, and tokens.
- The parser assumes the serialized representation matches ISL expression syntax for embedded sets/maps/affs; invalid embedded strings fail in the underlying readers.

## Test/Build Signals

- Round-trip tests should parse printed schedules containing every node kind and compare structural equality.
- Negative parser tests should cover missing keys, missing required child for marks, missing band schedule, missing expansion/contraction, unknown keys, and unexpected EOF.
- Band metadata tests should confirm `coincident`, `permutable`, and `options` are preserved after reading.
- Sequence/set tests should verify child list parsing and the invariant that their children are schedule-tree entries, normally filters in valid schedule trees.
- Build coverage depends on generated template inclusion; failures in `extract_key.c` or YAML list templates would surface here.
