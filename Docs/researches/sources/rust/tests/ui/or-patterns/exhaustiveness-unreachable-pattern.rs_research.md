# Research: sources/rust/tests/ui/or-patterns/exhaustiveness-unreachable-pattern.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: We wrap patterns in a tuple because top-level or-patterns were special-cased. We get two errors because recursive or-pattern expansion means we don't notice the two errors span a whole pattern. This could be better but doesn't matter much
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `unreachable_in_param`, `unreachable_in_binding`.
- Macros: `t_or_f`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.
- Macro expansion is part of the control path, so diagnostic spans and backtraces are as important as the final semantic result.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR unreachable pattern`, `ERROR unreachable`.
