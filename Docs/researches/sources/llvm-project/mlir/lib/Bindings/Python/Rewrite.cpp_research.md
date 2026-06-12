# Research: sources/llvm-project/mlir/lib/Bindings/Python/Rewrite.cpp

## Purpose
This file implements the Python `mlir.rewrite` binding layer, exposing rewrite pattern sets, pattern rewriters, conversion targets, type converters, greedy rewrite drivers, dialect conversion drivers, frozen pattern sets, and optional PDL pattern module integration.

## Important APIs/data structures
Core wrappers include `PyPatternRewriter`, `PyRewritePatternSet`, `PyConversionPatternRewriter`, `PyConversionTarget`, `PyTypeConverter`, `PyFrozenRewritePatternSet`, `PyGreedyRewriteConfig`, and `PyConversionConfig`. Enums map greedy rewrite strictness, region simplification level, and dialect-conversion folding mode. Optional PDL support adds `PyMlirPDLResultList` and `PyPDLPatternModule` under `MLIR_ENABLE_PDL_IN_PATTERNMATCH`. Public module functions include `apply_patterns_and_fold_greedily`, `walk_and_apply_patterns`, `apply_partial_conversion`, and `apply_full_conversion`.

## Control Flow
Python callables are retained in C callback user data and invoked when MLIR's rewrite or conversion engines match an operation. `PyRewritePatternSet::add` resolves an operation root from an OpView type or string, creates an `MlirRewritePattern`, converts the matched operation to a Python op view, calls the Python match/rewrite function, and maps falsy/`None` results to success. Conversion patterns additionally build an adaptor from converted operands and pass a `PyConversionPatternRewriter`. Pattern sets can be frozen, then applied by greedy or conversion drivers; failures raise `runtime_error` or `MLIRError` with captured diagnostics.

## Dependencies
The file depends on `Rewrite.h`, `mlir-c/Rewrite.h`, `mlir-c/IR.h`, `mlir-c/Support.h`, `mlir-c/Bindings/Python/Interop.h`, `Globals.h`, `IRCore.h`, `mlir/Config/mlir-config.h`, and nanobind. It uses many MLIR C rewrite/conversion APIs, Python C API reference counting through nanobind handles, and optional PDL APIs guarded by configuration.

## Integration Points
`MainModule.cpp` installs these bindings as `_mlir.rewrite`. The wrappers interoperate with IR wrappers from `_mlir.ir`, pattern handles shared by capsule interop, MLIR dialect conversion infrastructure, and optional PDL pattern modules. `Rewrite.h` provides the shared base rewriter API used here.

## Risks
The callback success convention is inverted relative to many Python APIs: falsy/`None` means rewrite success, truthy means failure. Lifetime safety depends on callback reference counting and `nb::keep_alive` annotations matching MLIR callback lifetimes. Pattern freezing rejects non-owning pattern sets. Optional PDL APIs are compiled only when `MLIR_ENABLE_PDL_IN_PATTERNMATCH` is enabled, so Python API availability is build-dependent. The listed source shows duplicated PDL constructor binding text and a suspicious extra brace in `PyFrozenRewritePatternSet`, which should be treated as a compile signal to verify the exact checked-out source.

## Test/build signals
Build signals include compiling with and without PDL support and linking against rewrite/conversion C APIs. Runtime tests should add Python rewrite and conversion patterns, freeze pattern sets, apply greedy rewrites to a module and operation, run walk-based application, exercise partial/full conversion failures with diagnostics, test `TypeConverter.convert_type`, test config property round trips, and verify capsule interop for frozen pattern sets.
