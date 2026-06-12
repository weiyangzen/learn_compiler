# Research: sources/llvm-project/mlir/python/mlir/runtime/np_to_memref.py

## Purpose
This module converts between NumPy arrays and MLIR runtime memref descriptors represented with ctypes. It supports ranked and unranked memrefs, scalar memrefs, complex values, float16/bfloat16, and selected float8 formats.

## Important APIs/Data Structures
ctypes structures include `C128`, `C64`, `F16`, `BF16`, `F8E5M2`, `F8E3M4`, `F8E4M3`, and `UnrankedMemRefDescriptor`. Factory functions `make_nd_memref_descriptor` and `make_zero_d_memref_descriptor` produce descriptor structures. Conversion APIs include `as_ctype`, `to_numpy`, `get_ranked_memref_descriptor`, `get_unranked_memref_descriptor`, `move_aligned_ptr_by_offset`, `unranked_memref_to_numpy`, and `ranked_memref_to_numpy`.

## Control Flow
`as_ctype` maps special NumPy or `ml_dtypes` dtypes to custom ctypes structures before falling back to `np.ctypeslib`. Descriptor construction stores allocated/aligned pointers, zero offset, shapes, and element strides converted from NumPy byte strides. Conversion back offsets the aligned pointer, creates a ctypes-backed NumPy array, applies shape/stride metadata via `as_strided`, and reinterprets special dtypes through `to_numpy`.

## Dependencies
The module depends on NumPy, ctypes, and optional `ml_dtypes`. It is re-exported by `mlir.runtime`.

## Integration Points
It is used with `mlir.execution_engine.ExecutionEngine.invoke` when passing NumPy buffers to JITed functions expecting MLIR memref descriptors or when reading memref outputs back into NumPy arrays.

## Risks
The descriptors borrow NumPy memory; callers must keep arrays alive while native code uses them. `as_strided` can expose invalid memory if descriptor shape/stride fields are corrupt. Optional low-precision types require `ml_dtypes`; conversion back asserts when unavailable.

## Test/Build Signals
Runtime requirements list NumPy and `ml_dtypes`. Test signals should include round-tripping ranked, unranked, zero-dimensional, strided, complex, and low-precision arrays through execution engine calls.
