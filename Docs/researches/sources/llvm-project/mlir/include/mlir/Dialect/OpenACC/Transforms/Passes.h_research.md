# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/Transforms/Passes.h

## Purpose
`Passes.h` is the public C++ declaration and registration header for OpenACC transform passes and specialization pattern population. It includes generated pass declarations from `Passes.td` and exposes helper functions used by pass implementations.

## Important APIs/Data Structures
- Generated pass declarations are included through `#define GEN_PASS_DECL` and `Passes.h.inc`.
- `populateACCSpecializeForDevicePatterns(RewritePatternSet &patterns)` fills patterns for specialized device code where host-side ACC constructs should be removed or transformed.
- `populateACCOrphanToHostPatterns(RewritePatternSet &patterns, OpenACCSupport &accSupport, bool enableLoopConversion)` converts orphan ACC operations to host-side equivalents when they are not inside or associated with compute regions.
- `populateACCHostFallbackPatterns(RewritePatternSet &patterns, OpenACCSupport &accSupport, bool enableLoopConversion)` populates full host fallback conversions when an OpenACC `if` clause selects host execution.
- Generated registration is included through `#define GEN_PASS_REGISTRATION`.

## Control Flow
Consumers include this header to construct or register passes and to populate rewrite pattern sets before applying greedy or conversion rewrites. The host paths consult `OpenACCSupport` and can optionally enable conversion of orphan `acc.loop` operations.

## Dependencies
The header includes Arith, MemRef, OpenACC, SCF, and MLIR pass headers. It forward-declares `func::FuncOp` and `acc::OpenACCSupport`, and it depends on generated `Passes.h.inc` from the transform CMake/TableGen target.

## Integration Points
MLIR tools, pipelines, and libraries use the generated registration APIs to make OpenACC passes available. Specialization pass implementations use the pattern-population functions and the shared templates in `ACCSpecializePatterns.h`.

## Risks
Generated include availability depends on the CMake TableGen target. Pattern-population APIs encode host/device specialization semantics, so mismatches between `OpenACCSupport` analysis and rewrite patterns can either leave illegal ACC ops behind or erase required constructs. The loop-conversion option must be selected consistently with the intended pipeline.

## Test/Build Signals
Build success requires `Passes.h.inc` to be generated before this header is compiled. Tests should cover pass registration, command-line pipeline parsing, device specialization, orphan-to-host conversion, host fallback conversion, and both settings of `enableLoopConversion`.
