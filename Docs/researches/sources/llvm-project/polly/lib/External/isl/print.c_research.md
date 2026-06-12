# Research: sources/llvm-project/polly/lib/External/isl/print.c

## Purpose
Implements or specializes isl printing support for textual/YAML output, with template files included by generated type-specific printers.

## Important APIs/Data Structures
- Preprocessor/configuration symbols: `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, `BASE`, and 12 more

## Control Flow
- Control flow is mostly template expansion or simple top-level declarations rather than standalone runtime logic.

## Dependencies
- Direct includes: `isl/ctx.h`, `isl/id.h`, `isl/space.h`, `isl/local_space.h`, `isl/set.h`, `isl/map.h`, `isl/union_set.h`, `isl/union_map.h`, `isl/polynomial.h`, `isl/constraint.h`, `isl/aff.h`, `isl/ast.h`, `isl/printer.h`, `isl/val.h`, `print_templ.c`, `print_templ.c`, `print_templ.c`, `print_templ.c`, and 26 more

## Integration Points
- Integrated into Polly through the vendored isl library. Public-facing behavior reaches Polly through isl APIs, while many files here are private implementation or generator templates.

## Risks
- Printer/template edits affect serialized forms and can break golden-output tests even when in-memory behavior is unchanged.

## Test/Build Signals
- Build signal is successful compilation of vendored isl within Polly; behavioral signal comes from isl/Polly tests that exercise the affected geometry, printing, schedule, or conversion path.

## Local Notes
- Source footprint: 105 lines in `print.c`.
- Local comment signal: undef BASE
- Local comment signal: undef BASE
- Local comment signal: undef BASE
