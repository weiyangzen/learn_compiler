# Research: sources/ninja/src/manifest_parser.h

## Purpose
Declares the concrete parser for Ninja manifest files and its policy options.

## Important APIs/Data Structures
- `DupeEdgeAction` and `PhonyCycleAction` enums document parser policy knobs, though only phony-cycle behavior is stored here.
- `ManifestParserOptions` carries `phony_cycle_action_`.
- `ManifestParser` subclasses `Parser` and exposes `ParseTest` for unit tests.
- Reused vectors `ins_`, `outs_`, and `validations_` reduce per-edge allocations.

## Control Flow
The public constructor binds the parser to `State` and `FileReader`. `ParseTest` makes parsing quiet and delegates to the private file parser. Private methods split statement-specific parsing and include handling.

## Dependencies
Includes `parser.h`, `<memory>`, and `<vector>`, and forward-declares `BindingEnv` and `EvalString`.

## Integration Points
Created by `ninja.cc`, tests, and the manifest perftest. It is the bridge between lexer tokens and build graph state.

## Risks
The parser stores a raw `BindingEnv*` and a reusable subparser, so scope lifetime is important. Header-visible options must stay aligned with command-line warning flags.

## Test/Build Signals
Compile coverage from all manifest-loading targets; parser behavior is validated heavily by `manifest_parser_test.cc`.
