# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/python/test_stress.py

## Purpose
This Python integration test stress-checks sparse tensor conversion chains by round-tripping a dense tensor through many sparse/dense encodings and back to the original dense tensor.

## Important APIs/Data Structures
`TypeConverter` maps numpy scalar/dtype values to MLIR IR types and back. `StressTest` owns the generated module, roundtrip type, JIT engine, and methods `build`, `writeTo`, `compile`, and `run`. The generated function uses `st.ConvertOp`, `bufferization.DeallocTensorOp` for intermediates, and `func.ReturnOp`.

## Control Flow
`main` checks `SUPPORT_LIB`, creates a sparsifier compiler, enumerates all dense/compressed level combinations and all rank permutations for a small rank-1 shape, builds a type list beginning and ending with a dense tensor, creates a numpy input, builds a module converting through all types in sequence, optionally writes raw and compiled modules to command-line paths, compiles/JITs, runs the function, and checks the result equals the original numpy input.

## Dependencies
It depends on ctypes, errno, itertools, numpy, MLIR Python `ir`, `runtime`, `bufferization`, `func`, `sparse_tensor`, and local `sparsifier`.

## Integration Points
The test exercises broad sparse conversion compatibility and memory cleanup through bufferization deallocation, using the same Python execution-engine path as the other sparse integration tests.

## Risks
The combinatorics grow quickly with rank, so the file intentionally uses a tiny shape/rank. Optional output filenames must not preexist. The test validates one path through all encodings rather than every pairwise conversion path.

## Test/Build Signals
The lit command expects `TEST: test_stress` and `Passed`. Numerical mismatch exits with `FAILURE`.
