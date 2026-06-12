# Research: sources/llvm-project/mlir/lib/ExecutionEngine/SparseTensor/File.cpp

## Purpose
This file implements sparse tensor file reader support for Matrix Market Exchange `.mtx` and extended FROSTT `.tns` inputs. It parses headers, records rank, nonzero count, dimension sizes, symmetry, and value-kind metadata for later sparse tensor construction.

## Important APIs/data structures
The methods are on `mlir::sparse_tensor::SparseTensorReader`: `openFile`, `closeFile`, `readLine`, `readHeader`, `assertMatchesShape`, `canReadAs`, `readMMEHeader`, and `readExtFROSTTHeader`. Internal metadata includes `filename`, `FILE *file`, fixed-width line storage, `idata`, `valueKind_`, and `isSymmetric_`.

## Control Flow
`readHeader` dispatches by filename extension to MME or FROSTT parsing. MME parsing reads the banner, lowercases tokens, validates matrix/coordinate/general-or-symmetric format, records field kind, skips comments, and parses rows, columns, and nonzeros. FROSTT parsing skips comments, reads rank and nonzeros, reads one dimension size per rank, and marks the value kind as undefined. `canReadAs` checks whether the parsed file value kind can be converted to a requested sparse tensor primary type.

## Dependencies
The implementation depends on `mlir/ExecutionEngine/SparseTensor/File.h`, sparse tensor primary-type predicates from the included API, and C file/string utilities. It uses `PRIu64`-style scanning through declarations supplied by the header chain.

## Integration Points
`SparseTensorRuntime.cpp` creates `SparseTensorReader` objects and uses them to read external tensor files into `SparseTensorStorage`. Parsed value kind controls whether a requested value type is accepted. `assertMatchesShape` lets runtime construction validate MLIR-provided shape metadata against file metadata.

## Risks
Errors call `fprintf` and `exit(1)`, so malformed input terminates the process. Format detection uses substring checks on the filename, not a strict suffix parser. The extended FROSTT assumptions are explicitly beyond the documented format. MME support is limited to coordinate sparse matrices with general or symmetric symmetry.

## Test/build signals
Coverage should include valid `.mtx` and `.tns` headers, comments, pattern/integer/real/complex field compatibility, symmetric MME metadata, unknown extensions, corrupt headers, and shape mismatch assertions. Build success requires the sparse tensor headers and enum/value-kind helpers to stay consistent with this implementation.
