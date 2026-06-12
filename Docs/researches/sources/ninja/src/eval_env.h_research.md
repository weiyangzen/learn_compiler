# Research: sources/ninja/src/eval_env.h

## Purpose

Declares the environment and parsed-string types used to evaluate Ninja variables and rule bindings.

## Important APIs/Data Structures

Defines abstract `Env`, `EvalString`, `Rule`, and `BindingEnv`. Important members include token lists, rule binding maps, parent environment pointer, `Rule::Phony`, and `Rule::IsReservedBinding`.

## Control Flow

Parsing code builds `EvalString` objects with raw and special tokens; later evaluation asks an `Env` for variable values and returns expanded strings.

## Dependencies

Depends on standard containers, `memory`, `string`, `vector`, and `string_piece.h`.

## Integration Points

Provides the common data model for manifest parsing, graph command expansion, dyndep parsing, and built-in rule storage.

## Risks

Bindings are stringly typed and default missing variables to empty strings. Parent environment lifetime must exceed child use.

## Test/Build Signals

Build signal is broad inclusion throughout Ninja; behavior is primarily tested through parser, graph, and dyndep unit tests.
