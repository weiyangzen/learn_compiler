# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/Utils/Chipset.h

## Purpose
Provides a compact AMDGPU gfx chipset version representation and comparison utilities.

## Important APIs/data structures
`mlir::amdgpu::Chipset` stores decimal major, hexadecimal minor, and hexadecimal stepping components. `Chipset::parse(StringRef)` returns `FailureOr<Chipset>`. Tuple-based comparison operators allow ordering and equality checks. `hasOcpFp8` encodes an FP8 feature predicate.

## Control flow
Parsing is delegated to the implementation. Comparisons call `asTuple()`, so ordering is lexicographic over `(major, minor, stepping)`.

## Dependencies
Includes MLIR support aliases and `<tuple>`.

## Integration points
AMDGPU passes and lowerings use this to interpret target strings such as `gfx90a`, `gfx942`, and `gfx1103`, including pass options in AMDGPU transforms.

## Risks
The encoding mixes decimal and hexadecimal interpretation; parsing bugs can silently select wrong feature gates. Feature helpers such as `hasOcpFp8` must be updated as target support evolves.

## Test/build signals
Unit tests should cover parse success/failure, lexicographic comparisons, and feature predicates around boundary chipsets like gfx950 and gfx1200.
