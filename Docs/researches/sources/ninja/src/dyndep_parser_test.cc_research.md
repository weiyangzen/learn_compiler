# Research: sources/ninja/src/dyndep_parser_test.cc

## Purpose

Defines focused unit coverage for the dyndep parser grammar and semantic mapping to graph edges.

## Important APIs/Data Structures

Uses `DyndepParserTest` with `State`, `VirtualFileSystem`, `DyndepFile`, `AssertParse`, and initial manifest state containing `out` and `otherout` from one producing edge.

## Control Flow

Each test builds an input string, parses it with `ParseTest`, and checks either exact lexer error text or resulting `DyndepFile` entries for restat, implicit input nodes, and implicit output nodes.

## Dependencies

Depends on `dyndep_parser.h`, `dyndep.h`, `graph.h`, `state.h`, and `test.h`.

## Integration Points

Protects the format consumed by `DyndepLoader` and therefore the dynamic-dependency path in `DependencyScan`.

## Risks

Exact error strings make the tests sensitive to lexer diagnostics and caret placement. The fixture maps two outputs to one edge, so duplicate-through-other behavior is intentionally covered.

## Test/Build Signals

Run in the unit test binary; pass signals are successful parsing for version 1 variants and precise rejection of unsupported versions, duplicate statements, explicit deps, order-only deps, and bad bindings.
