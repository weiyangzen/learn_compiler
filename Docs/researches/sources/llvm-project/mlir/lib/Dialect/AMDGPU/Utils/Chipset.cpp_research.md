# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/Utils/Chipset.cpp

## Purpose
Parses AMDGPU chipset names into structured major, minor, and stepping version fields.

## Important APIs/data structures
`Chipset::parse(StringRef name)` returns `FailureOr<Chipset>`. The accepted spelling begins with `gfx` and encodes major as decimal digits before the final two characters, with minor and stepping parsed as hexadecimal nibbles.

## Control Flow
The parser consumes `gfx`, rejects too-short names, splits the remaining string into major, minor, and stepping substrings, parses major in base 10 and minor/stepping in base 16, and returns a constructed `Chipset`.

## Dependencies
Depends on `mlir/Dialect/AMDGPU/Utils/Chipset.h` and LLVM `StringRef`.

## Integration Points
Used by AMDGPU transforms such as atomics emulation to choose chipset-specific legality.

## Risks
Parsing assumes the final two characters are hex minor and stepping fields. Nonstandard GPU names or future naming schemes may fail unless the parser is updated.

## Test/build signals
Tests should cover valid names such as `gfx908`, `gfx90a`, `gfx950`, invalid prefixes, too-short strings, and invalid numeric characters.
