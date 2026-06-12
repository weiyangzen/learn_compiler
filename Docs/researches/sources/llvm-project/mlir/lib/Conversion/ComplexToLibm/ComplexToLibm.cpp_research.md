# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToLibm/ComplexToLibm.cpp

## Purpose
Rewrites selected scalar Complex dialect operations into calls to standard C libm complex functions.

## Important APIs/data structures
`ComplexTypeResolver` chooses float vs double libm names from `complex<f32>` or `complex<f64>` result types. `FloatTypeResolver` does the same for operations returning real floats, such as abs and angle. `ScalarOpToLibmCall` declares a private `func.func` if needed and replaces the op with `func.call`.

## Control Flow
Pattern population registers mappings such as `complex.pow` to `cpowf`/`cpow`, `sqrt` to `csqrtf`/`csqrt`, `abs` to `cabsf`/`cabs`, and `angle` to `cargf`/`carg`. The pass marks Func legal and the targeted Complex ops illegal, then applies partial conversion over the module.

## Dependencies
Uses Complex and Func dialects, symbol tables, pattern rewriting, generated pass base code, and dialect conversion.

## Integration Points
Useful in pipelines that want complex functions delegated to platform libm before further lowering Func calls and ABI details.

## Risks
Only f32 and f64 are accepted. Existing symbol names are reused without signature reconciliation beyond an assertion that the symbol is function-like. The pass intentionally targets a fixed set of ops; other Complex ops remain untouched unless another pass handles them.

## Test/build signals
Tests should cover float/double dispatch, declaration insertion at symbol-table start, reuse of existing declarations, real-result ops, unsupported element types, and failure when illegal ops are not converted.
