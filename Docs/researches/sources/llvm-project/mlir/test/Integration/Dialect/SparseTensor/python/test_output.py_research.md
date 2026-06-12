# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/python/test_output.py

## Purpose
This Python integration test verifies `sparse_tensor.out` file output for multiple sparse encodings, including COO/CSR/DCSR/CSC/DCSC-style combinations and a block sparse row-style map.

## Important APIs/Data Structures
`boilerplate` creates a `func.func @main` that builds a sparse constant tensor, converts it to a supplied `st.EncodingAttr`, and writes it to an `!llvm.ptr` path using `sparse_tensor.out`. `expected` returns exact extended FROSTT text for three ordering/blocking cases. `build_compile_and_run_output` compiles, invokes, reads a temporary `.tns` file, and compares exact contents.

## Control Flow
`main` checks `SUPPORT_LIB`, prints a label, builds level-type and ordering combinations with 8- and 64-bit metadata, compiles/runs each encoding, then constructs a 4-level BSR-like encoding using affine floor-div/mod maps and runs that case. It counts successful cases and prints `Passed 21 tests`.

## Dependencies
It depends on ctypes, tempfile, MLIR Python `ir`, sparse tensor dialect bindings, local `sparsifier`, and the C runner utilities support library.

## Integration Points
The test validates the runtime text-output path for sparse tensors across level formats, dimension orderings, metadata widths, and non-identity level/dimension maps.

## Risks
The comparison is byte-for-byte and sensitive to output sorting, one-based coordinate formatting, headers, and zero-filled BSR blocks. The code uses `is` for integer comparison in `expected`, which works for these small interned constants but is stylistically fragile.

## Test/Build Signals
The lit check expects `TEST: test_output` and `Passed 21 tests`; failures call `quit("FAILURE")`.
