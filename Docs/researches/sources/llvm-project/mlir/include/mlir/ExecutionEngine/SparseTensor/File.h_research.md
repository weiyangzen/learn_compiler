# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/SparseTensor/File.h

## Purpose

`File.h` declares and partially implements sparse tensor file reading for Matrix Market Exchange and extended FROSTT-style tensor files.

## Important APIs and Data Structures

`SparseTensorReader` owns filename, file handle, parsed header state, dimension metadata, and a line buffer. `ValueKind` distinguishes invalid, pattern, real, integer, complex, and undefined values. Public APIs include `create`, `openFile`, `closeFile`, `readHeader`, `canReadAs`, `isPattern`, `isSymmetric`, rank/NSE/dimension getters, shape assertion, `readSparseTensor`, and `readToBuffers`. Detail helpers parse scalar or complex values.

## Control Flow

Clients create a reader, parse and validate the header, then either read a COO and build `SparseTensorStorage` or fill coordinate/value buffers directly. Reading converts 1-based file coordinates to 0-based coordinates, applies `MapRef` dimension-to-level mapping, parses pattern or explicit values, tracks sortedness for buffer output, closes the file, and returns the populated structure.

## Dependencies

It depends on `MapRef.h`, sparse tensor `Storage.h`, MLIR complex support, C file IO, and standard file streams. Template code also depends on `SparseTensorCOO`.

## Integration Points

This header is used by sparse tensor runtime entry points that load external datasets into MLIR sparse tensor storage according to the requested level encoding and dimension/level maps.

## Risks

The reader uses fixed-size `idata[512]` and `line[1025]` buffers. It exits the process on incompatible element types in `create`. Symmetric expansion behavior is not visible in this header and must match implementation. Empty files or zero-NSE inputs require care because `readToBuffersLoop` reads the first element before looping.

## Test/Build Signals

Signals include parsing tests for MME and FROSTT headers, pattern/real/integer/complex value tests, shape mismatch diagnostics, coordinate mapping tests, sortedness reporting tests, and end-to-end storage loading tests.
