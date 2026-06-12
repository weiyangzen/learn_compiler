# Research: sources/ninja/src/explanations.cc

## Purpose

Implements collection and printing of `-d explain` diagnostic messages keyed by graph item pointers.

## Important APIs/Data Structures

`Explanations` owns an unordered map from `const void*` to message vectors and optional `Status*`. `OptionalExplanations` is a null-safe wrapper with matching forwarding methods.

## Control Flow

`Record` formats into a fixed buffer and appends to the keyed list. `ExplainEdge` collects messages for all outputs and prints them with a `ninja explain:` prefix, starting a fresh status line if needed. Dyndep loading emits a direct explanation.

## Dependencies

Depends on `explanations.h`, `graph.h`, `status_printer.h`, stdarg/stdio, and STL containers.

## Integration Points

Integrated with graph dirty checking, dep loading, dyndep loading, and status output so rebuild reasons can be emitted at the right time.

## Risks

Messages are keyed by raw pointers, so they are valid only while graph objects remain stable. The 1024-byte formatting buffer truncates long explanations silently via `vsnprintf` behavior.

## Test/Build Signals

Covered directly by `explanations_test.cc` for record/lookup/null-wrapper behavior and indirectly by graph dirty explanations.
