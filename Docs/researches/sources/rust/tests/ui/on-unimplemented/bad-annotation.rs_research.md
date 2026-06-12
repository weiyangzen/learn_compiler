# Research: sources/rust/tests/ui/on-unimplemented/bad-annotation.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: / Builds a container with elements from an external iterator.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `my_from_iter`.
- Traits: `Foo`, `MyFromIterator`, `NoContent`, `ParameterNotPresent`, `NoPositionalArgs`, `EmptyMessage`, `Invalid`, `DuplicateMessage`, `OnInWrongPosition`, `EmptyOn`, `ExpectedPredicateInOn`, `OnWithoutDirectives`, ... .

## Control Flow
- The file is declarative; compiletest drives compilation and checks the resulting diagnostics or build mode.

## Dependencies
- Unstable features enabled: `rustc_attrs`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `WARN missing options for `rustc_on_unimplemented` attribute`, `NOTE part of`, `WARN there is no parameter `C` on trait `ParameterNotPresent``, `WARN positional arguments are not permitted in diagnostic attributes`, `NOTE remove this format argument`, `WARN malformed `rustc_on_unimplemented` attribute`.
