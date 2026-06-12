# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/EmulateWideInt.cpp

## Purpose

This file implements MemRef support for wide integer emulation. It rewrites MemRef allocations, loads, and stores so memrefs with integer element widths wider than a configured maximum use converted element types supplied by `arith::WideIntEmulationConverter`.

## Important APIs/data structures

- `ConvertMemRefAlloc` rewrites `memref.alloc` to the converted memref type while preserving dynamic sizes, symbols, and alignment.
- `ConvertMemRefLoad` rewrites loads to produce the converted result type and preserves indices and the `nontemporal` attribute.
- `ConvertMemRefStore` rewrites stores to the converted memref type while preserving value, memref, indices, and `nontemporal`.
- `EmulateWideIntPass` configures legality and applies Arith plus MemRef conversion patterns.
- `populateMemRefWideIntEmulationPatterns` registers MemRef conversion patterns.
- `populateMemRefWideIntEmulationConversions` adds `MemRefType` element-type conversion for too-wide integer element types.

## Control Flow

The pass first validates that `widestIntSupported` is a power of two and at least two. It creates an `arith::WideIntEmulationConverter`, adds MemRef conversions, and defines a dynamic legality target for Arith, MemRef, and Vector dialect operations based on `typeConverter.isLegal`.

It populates common Arith wide-int emulation patterns, then MemRef-specific alloc/load/store patterns, and applies partial conversion to the current operation. MemRef type conversion leaves non-integer element memrefs and already legal integer widths unchanged. For wider integer element types, it converts the element type and clones the memref with the same shape/layout/memory space and the converted element type.

## Dependencies

The file depends on Arith IR and wide-int emulation converter/patterns, MemRef IR and transform pass declarations, Vector IR, dialect conversion, and LLVM support utilities. It uses generated pass declarations from `Passes.h.inc`.

## Integration Points

This pass is part of MemRef transforms and complements Arith wide integer emulation. The MemRef conversion patterns ensure memory operations remain type-consistent after arithmetic values are converted. Vector dialect is included in dynamic legality because wide integer emulation may interact with vector operations handled by the shared converter.

## Risks

Only `memref.alloc`, `memref.load`, and `memref.store` have explicit rewrite patterns here. Other MemRef operations must already be legal or handled by other conversions. The conversion preserves memref shape and layout while changing element type; downstream lowering must understand the converted value representation produced by the Arith wide-int converter. Invalid `widestIntSupported` silently causes pass failure without attempting recovery.

## Test/build signals

Tests should cover pass failure for invalid maximum width, no-op behavior for legal widths and non-integer element types, alloc/load/store conversion for wide integer memrefs, preservation of dynamic sizes/symbols/alignment/nontemporal attributes, and mixed Arith/MemRef pipelines where converted values flow through memory. Build signals include successful linkage to Arith transforms, MemRef pass definitions, Vector dialect, and dialect conversion.
