# Research: sources/ninja/src/manifest_parser.cc

## Purpose
Parses `.ninja` manifest text into `State` graph objects: pools, rules, variable bindings, edges, defaults, includes, and subninjas.

## Important APIs/Data Structures
- `ManifestParser::Parse`, `ParsePool`, `ParseRule`, `ParseLet`, `ParseDefault`, `ParseEdge`, and `ParseFileInclude`.
- `State`, `BindingEnv`, `Rule`, `Edge`, `Node`, `EvalString`, and `Lexer`.
- Options control phony self-cycle handling.

## Control Flow
`Parse` dispatches by lexer token. Pools require a non-negative `depth`; rules require reserved bindings and a command; lets evaluate into the current environment. Edges parse explicit/implicit outputs, explicit/implicit/order-only inputs, validations, edge-local bindings, pool selection, canonicalized node wiring, phony cycle filtering, and dyndep validation. Includes reuse the current scope, while subninjas use a child `BindingEnv`.

## Dependencies
Depends on `graph.h`, `state.h`, `util.h`, `version.h`, the base `Parser`, and the lexer/evaluation environment.

## Integration Points
`ninja.cc` loads manifests through this parser before running builds or tools. Tests and perftests exercise correctness and parse speed.

## Risks
Late evaluation of paths can produce less precise error locations. Duplicate output handling mutates state while parsing. Include/subninja scoping must preserve compatibility. Dyndep must remain an input to avoid unsafe dynamic dependency loading.

## Test/Build Signals
`manifest_parser_test.cc` covers syntax, errors, scoping, canonicalization, defaults, implicit outputs, validations, pools, and dyndep. `manifest_parser_perftest.cc` tracks parse/evaluation cost.
