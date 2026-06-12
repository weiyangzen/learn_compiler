# Research: sources/ninja/src/explanations.h

## Purpose

Declares the diagnostics container and nullable forwarding wrapper used for Ninja explain mode.

## Important APIs/Data Structures

APIs include `Record`, `RecordArgs`, `ExplainEdge`, `LookupAndAppend`, `ExplainDyndepLoad`, and `OptionalExplanations::ptr`.

## Control Flow

Callers either hold an `Explanations` instance when explain output is enabled or pass null through `OptionalExplanations` to make recording no-op.

## Dependencies

Depends on `<stdarg.h>`, strings, unordered maps, vectors, and forward declarations for `Edge`, `Node`, and `Status`.

## Integration Points

Provides a low-friction hook for graph and loader code to add rebuild reasons without forcing all call sites to branch on a global debug flag.

## Risks

Pointer-keyed storage cannot outlive the graph objects it describes. Format strings must match arguments because the API is varargs-based.

## Test/Build Signals

Compiled with `explanations.cc`; direct tests cover append ordering and null wrapper no-op behavior.
