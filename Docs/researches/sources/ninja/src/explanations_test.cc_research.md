# Research: sources/ninja/src/explanations_test.cc

## Purpose

Tests the explanation map and optional wrapper behavior independently of the full graph.

## Important APIs/Data Structures

Uses a `MakeItem` helper to create stable fake pointer keys, then exercises `Explanations` and `OptionalExplanations` with and without a parent object.

## Control Flow

Tests record multiple messages per key, append lookups into an existing vector, formatted varargs text, missing keys, and null-wrapper no-op behavior.

## Dependencies

Depends on `explanations.h` and `test.h`.

## Integration Points

Protects the data-collection side of explain mode used by graph dirty checking and dyndep loading.

## Risks

Does not test stderr printing or `Status::NewLine`; those remain integration risks in status output paths.

## Test/Build Signals

Run in the unit test binary; signals are vector sizes and exact message ordering/content.
