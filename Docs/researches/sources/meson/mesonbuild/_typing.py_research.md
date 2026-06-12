# Research: sources/meson/mesonbuild/_typing.py

## Purpose
Meson typing helper module defining protocols used to express immutable or string-like interfaces in type annotations.

## Important APIs/Data Structures
Exports `Protocol` from `typing_extensions` and `ImmutableListProtocol`. Also defines `StringProtocol` and `SizedStringProtocol`, though they are not listed in `__all__`. `ImmutableListProtocol[T]` includes sequence-like dunder methods, comparisons, `count`, `index`, and `copy()` returning a mutable list.

## Control Flow
Import flow creates a type variable, defines structural protocols, and performs no runtime logic beyond class definitions.

## Dependencies
Depends on Python `typing` and `typing_extensions.Protocol`.

## Integration Points
Used by Meson modules that want to return list-like cached values without advertising mutation of the original object, while still permitting callers to `copy()` before mutation.

## Risks
Risks are type-only: the protocol must stay aligned with actual immutable list-like objects Meson returns. The comment about Python 3.8 is stale relative to current Python requirements and could confuse future cleanup.

## Test/Build Signals
Signals are static type checks such as mypy runs; runtime behavior is limited to imports.
