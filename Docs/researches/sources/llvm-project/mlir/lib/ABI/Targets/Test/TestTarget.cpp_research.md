# Research: sources/llvm-project/mlir/lib/ABI/Targets/Test/TestTarget.cpp

## Purpose
Implements a predictable, non-real ABI target used to test MLIR ABI rewrite infrastructure and parse injected ABI classifications from attributes.

## Important APIs/data structures
`classify` returns a `FunctionClassification` with one `ArgClassification` for the return and each argument. `classifyOne` produces Ignore, Extend, Direct, or Indirect decisions. `parseClassificationAttr` parses a dictionary with `return` and `args` entries into a `FunctionClassification`. `parseOne` handles per-argument classification dictionaries.

## Control Flow
Classification ignores `NoneType`, extends integers and indexes below 32 bits, passes integers at least 32 bits and floats/vectors/memrefs directly, ignores unknown non-data-layout types, directly passes data-layout types up to 16 bytes, and indirectly passes larger types with byval alignment. Attribute parsing validates required keys, rejects unknown keys, parses kind-specific fields, and returns `std::nullopt` after emitting diagnostics on schema errors.

## Dependencies
Depends on the test target header, MLIR builtin types and attributes, data layout interfaces, ABI classification types, and LLVM alignment/power-of-two helpers.

## Integration Points
ABI tests can either use deterministic classification or attach classification attributes to exercise ABI shapes that the test target does not naturally produce. The parser supports direct, extend, indirect, ignore, and expand kinds.

## Risks
The target intentionally is not a real ABI and must not be treated as one. Unknown dialect-specific types without data layout are ignored, which is graceful for tests but not target-accurate. Parser schema is strict; adding optional keys requires updating `knownArgKeys`.

## Test/build signals
Tests should cover every classification branch, indirect alignment validation, signed versus zero extension, top-level and per-argument unknown key diagnostics, missing required fields, non-dictionary args entries, and injected expand classifications.
