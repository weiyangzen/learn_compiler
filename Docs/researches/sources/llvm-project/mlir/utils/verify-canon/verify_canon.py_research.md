# Research: sources/llvm-project/mlir/utils/verify-canon/verify_canon.py

## Purpose
This Python helper prepares MLIR canonicalization examples for Alive2 comparison. It optionally filters an input MLIR file to selected functions, produces original and canonicalized LLVM IR, prefixes symbols so both variants can coexist, links them into one LLVM IR module, and prints the result for copying into Alive2.

## Important APIs/Data Structures
The script exposes three helper functions. `filter_funcs(ir, funcs)` returns the original MLIR bytes when no function list is provided, otherwise runs `mlir-opt --symbol-privatize=exclude=<names> --symbol-dce` to retain selected symbols. `add_func_prefix(src, prefix)` performs a simple textual replacement of every `@` with `@<prefix>`. `merge_ir(chunks)` writes LLVM IR byte chunks to temporary `.ll` files and invokes `llvm-link -S`.

The command-line API is built with `argparse`: one positional `file` argument and an optional `-f`/`--func-names` list. Internal data is passed mostly as bytes between subprocesses, with UTF-8 decoding only for symbol prefix insertion.

## Control Flow
The main block parses arguments, reads the input file as bytes, and applies optional function filtering. It then runs `mlir-opt --convert-to-llvm` on the original IR and `mlir-opt -canonicalize --convert-to-llvm` on the same filtered input. Both results are translated with `mlir-translate -mlir-to-llvmir`, decoded as UTF-8, prefixed as `src_` and `tgt_`, relinked by `llvm-link -S`, and printed to stdout.

## Dependencies
Runtime dependencies are Python standard-library modules: `subprocess`, `tempfile`, `sys`, `pathlib.Path`, and `argparse.ArgumentParser`. External tool dependencies are `mlir-opt`, `mlir-translate`, and `llvm-link` on `PATH`. The script also assumes the input MLIR can be lowered by `--convert-to-llvm`.

## Integration Points
The intended integration point is the MLIR canonicalization testing workflow. A developer can run `python verify_canon.py canonicalize.mlir -f func1 func2` to generate a single IR file containing source and target functions that Alive2 can compare. It fits around MLIR pass pipelines rather than inside the build system.

## Risks
`add_func_prefix` replaces every `@` character, so it may rewrite non-symbol text if such text survives in LLVM IR. `NamedTemporaryFile` objects are not explicitly closed before `llvm-link`, relying on object lifetime and platform behavior. Failures from external tools propagate as `CalledProcessError` without custom diagnostics. The filter stage assumes symbol names passed with `-f` are suitable for the comma-separated `exclude` option.

## Test/Build Signals
The strongest test signal is a complete run that exits successfully and emits linked LLVM IR containing both `@src_...` and `@tgt_...` symbols. Failures usually indicate missing LLVM/MLIR tools, invalid input MLIR, failed lowering, failed translation, or broken linking. The file has no local unit tests or packaging metadata.
