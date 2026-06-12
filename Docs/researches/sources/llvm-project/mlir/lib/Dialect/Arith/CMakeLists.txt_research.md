# Research: sources/llvm-project/mlir/lib/Dialect/Arith/CMakeLists.txt

## Purpose

This top-level Arith dialect CMake file wires the Arith subdirectories into the MLIR build. It is intentionally minimal and delegates actual library, transform, and utility target definitions to child directories.

## Important APIs/data structures

The only build API used here is `add_subdirectory`. It adds `IR`, `Transforms`, and `Utils` below `mlir/lib/Dialect/Arith`.

## Control Flow

CMake processes this file in order. First it enters the `IR` subdirectory, which defines the Arith dialect IR library and related generated canonicalization target. It then enters `Transforms`, which is expected to define transformation passes and rewrite support for Arith. Finally it enters `Utils`, which is expected to define reusable helper libraries for the dialect.

## Dependencies

This file depends on CMake's standard directory processing and on each child directory containing its own `CMakeLists.txt`. It does not name LLVM or MLIR targets directly.

## Integration Points

The file is the build integration point between the parent dialect tree and Arith's internal components. If a new Arith subcomponent is added at the same level as `IR`, `Transforms`, or `Utils`, it must be listed here to be visible to the normal MLIR build.

## Risks

The main risk is omission. A new subdirectory that is not added here will not be built, generated, or installed through the normal parent traversal. Ordering can also matter if later subdirectories rely on targets defined by earlier ones; this file currently builds `IR` before transform and utility layers, matching the usual dependency direction.

## Test/build signals

The primary signal is CMake configuration and target discovery. A successful MLIR configure should process this file and expose Arith IR, transform, and utility targets. Missing subdirectory errors, unknown target errors from children, or transform/utility targets absent from generated build files would indicate a problem here.
