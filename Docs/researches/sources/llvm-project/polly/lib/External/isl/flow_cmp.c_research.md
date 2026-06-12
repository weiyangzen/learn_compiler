# Research: sources/llvm-project/polly/lib/External/isl/flow_cmp.c

## Purpose
`flow_cmp.c` compares two YAML descriptions of `isl_union_flow` objects field by field for equality.

## Important APIs/data structures
It defines `struct options` with `flow1` and `flow2` arguments, uses `isl_stream`, `isl_union_map`, YAML stream helpers, and a generated `read_union_map` from `read_in_string_templ.c`.

## Control flow
The program opens both files, starts YAML mappings, then advances through fields in lockstep. For each field it consumes the key token in both streams, reads the corresponding union maps, compares them with `isl_union_map_is_equal`, and exits failure if either file is malformed, lengths differ, or a field differs. It then reads mapping ends and exits success.

## Dependencies
It depends on isl argument parsing, stream/YAML helpers, union-map parsing/equality, and standard file I/O.

## Integration points
It is intended for tests that compare generated flow output against expected YAML while allowing isl's union-map semantic equality per field.

## Risks
It expects fields to appear in the same order and does not compare key names, only consumes identifier tokens. That means swapped equal-valued fields could pass incorrectly, while reordered equivalent YAML fails if values differ by position.

## Test/build signals
Tests should include equal flow files, unequal field values, shortened files, malformed YAML, and field-order sensitivity.
