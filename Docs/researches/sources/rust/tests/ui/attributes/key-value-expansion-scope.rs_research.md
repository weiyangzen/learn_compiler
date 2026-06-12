# Research: sources/rust/tests/ui/attributes/key-value-expansion-scope.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/key-value-expansion-scope.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `before`, `f`, `block`, `after`, `main`, `in_root`, `in_mod`, `in_mod_escape`, `in_block`.
Attributes and feature gates: `doc`, `macro_use`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`.
Inline diagnostics/signals: `ERROR cannot find macro `in_root``, `| WARN this was previously accepted by the compiler`, `ERROR cannot find macro `in_mod` in this scope`, `ERROR cannot find macro `in_mod_escape``, `ERROR cannot find macro `in_block` in this scope`, `ERROR cannot find macro `in_root` in this scope`, `ERROR cannot find macro `in_mod_escape` in this scope`, `ERROR cannot find macro `in_mod``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 73 source lines; 0 `async` tokens; 0 `.await` tokens; 33 attribute lines; 28 inline diagnostic markers.
