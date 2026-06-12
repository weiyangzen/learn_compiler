# Research: sources/ninja/src/dyndep_parser.cc

## Purpose

Parses `.dd` dyndep file syntax into `DyndepFile` records without directly updating graph edges.

## Important APIs/Data Structures

Implements `DyndepParser::Parse`, `ParseDyndepVersion`, `ParseLet`, and `ParseEdge`; uses `Lexer`, `EvalString`, `BindingEnv`, `DyndepFile`, `Dyndeps`, `State::LookupNode`, and `State::GetNode`.

## Control Flow

Parsing requires `ninja_dyndep_version` before any `build` statement, accepts only version 1.0, then parses one existing explicit output, optional implicit outputs, `: dyndep`, optional implicit inputs, and a single optional `restat` binding.

## Dependencies

Depends on `dyndep.h`, `graph.h`, `state.h`, `util.h`, and `version.h` through the parser/lexer infrastructure.

## Integration Points

Feeds `DyndepLoader`, which later applies parsed implicit inputs/outputs and restat state to the graph.

## Risks

The grammar intentionally rejects explicit inputs/outputs and order-only inputs. Errors must keep precise lexer locations because tests assert exact messages.

## Test/Build Signals

Covered by `dyndep_parser_test.cc` for version handling, malformed syntax, duplicates, implicit input/output capture, restat, and multi-edge files.
