# Research: sources/llvm-project/mlir/include/mlir/IR/RegionKindInterface.td

## Purpose

`RegionKindInterface.td` defines the TableGen operation interface used by MLIR operations to describe the semantics of their regions. It distinguishes SSA-style control-flow regions from graph regions without SSA dominance requirements.

## Important APIs/Data Structures

- `def RegionKindInterface : OpInterface<"RegionKindInterface">` defines the generated interface.
- The interface namespace is `::mlir`.
- Static method `getRegionKind(unsigned index) -> ::mlir::RegionKind` returns the kind of a region.
- Static method `hasSSADominance(unsigned index) -> bool` defaults to `getRegionKind(index) == ::mlir::RegionKind::SSACFG`.
- `def HasOnlyGraphRegion : NativeOpTrait<"HasOnlyGraphRegion">` mirrors the C++ trait.
- `def GraphRegionNoTerminator` combines `NoTerminator`, `SingleBlock`, `RegionKindInterface`, and `HasOnlyGraphRegion`.

## Control Flow

This file is declarative TableGen input. MLIR TableGen generates C++ interface declarations/definitions included by `RegionKindInterface.h`. Operation definitions opt into the interface and provide static region-kind behavior, or use the graph-region trait list when all requirements apply.

## Dependencies

The file includes `mlir/IR/OpBase.td`, which supplies `OpInterface`, `StaticInterfaceMethod`, `NativeOpTrait`, `TraitList`, and common operation traits such as `NoTerminator` and `SingleBlock`.

## Integration Points

- Operation ODS definitions include this interface to define region semantics.
- Generated C++ is consumed by `RegionKindInterface.h`.
- Dominance, verification, and transformations use the generated methods through operation interface queries.
- `GraphRegionNoTerminator` provides a reusable trait list for simple graph-region operations.

## Risks

- `hasSSADominance` defaults from `getRegionKind`; custom overrides must remain consistent.
- `GraphRegionNoTerminator` is only correct for single-block graph regions that genuinely require no terminator.
- Incorrect region indices in implementations can mislead dominance and verifier logic.

## Test/Build Signals

The TableGen file is guarded by `MLIR_IR_REGIONKINDINTERFACE`. Build signals include successful interface generation and compilation of operations using the interface or trait list. Tests should verify generated method dispatch, default `hasSSADominance`, graph-region trait behavior, and verifier/dominance behavior for graph versus SSA CFG regions.
