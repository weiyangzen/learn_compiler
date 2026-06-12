# Research: sources/llvm-project/mlir/lib/Support/TypeID.cpp

## Purpose
Implements fallback implicit `TypeID` registration and defines the built-in self-owning `TypeID` for `void`.

## Important APIs/data structures
`ImplicitTypeIDRegistry` maps type-name strings to allocated `TypeID`s under a read/write mutex. `detail::FallbackTypeIDResolver::registerImplicitTypeID` exposes the registry.

## Control Flow
Lookup rejects anonymous-namespace type names in debug builds, checks the map under a reader lock, then inserts under a writer lock and allocates a new `TypeID` if needed.

## Dependencies
Depends on `TypeID.h`, LLVM dense maps, string refs, debug/RW mutex support, signals, and raw streams.

## Integration Points
Used when MLIR types rely on implicit TypeID resolution rather than explicit `MLIR_DEFINE_EXPLICIT_TYPE_ID` declarations.

## Risks
Implicit IDs use type-name strings, which are unsafe for anonymous namespace types; debug builds intentionally fatal-error for that case. StringRef key lifetime must be stable for registered names.

## Test/build signals
TypeID tests should cover implicit registration uniqueness, explicit void ID availability, and debug anonymous-namespace rejection.
