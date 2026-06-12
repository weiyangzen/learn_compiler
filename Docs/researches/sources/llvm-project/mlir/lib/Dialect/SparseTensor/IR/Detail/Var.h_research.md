# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/Detail/Var.h

## Purpose

`Var.h` defines the variable model used by sparse tensor dimension/level map parsing. It represents symbols, dimensions, and levels as compact typed values, tracks ranks, supports variable sets, and declares a parser-time environment for resolving named and implicit variables.

## Important APIs/data structures

- `VarKind` distinguishes `Symbol`, `Dimension`, and `Level`.
- `toChar(VarKind)` maps variable kinds to textual prefixes `s`, `d`, and `l`.
- `Var` packs kind and number into an unsigned storage value.
- `SymVar`, `DimVar`, and `LvlVar` provide typed wrappers with RTTI-style `isa`, `cast`, and `dyn_cast` support.
- `Ranks` stores per-kind ranks and validates `Var` and `DimLvlExpr` references.
- `VarSet` stores per-kind `SmallBitVector` sets sized by `Ranks`.
- `VarInfo` records parser metadata: source name, source location, stable ID, optional bound number, and kind.
- `Policy` controls lookup-or-create behavior.
- `VarEnv` owns parser state for named variables, next numbers, binding, and unbound-variable diagnostics.

## Control Flow

The header models parsing as two phases: a variable name can be discovered first and bound later, then converted to a concrete `Var` only after its number is known. `VarInfo::ID` is distinct from `Var::Num` so `VarEnv` can discover names in arbitrary order while assigning numbers in binding order. `Ranks` and `VarSet` then provide post-parse validation and used-variable tracking.

The packed representation reserves low bits for `VarKind` and high bits for `Var::Num`, enabling the typed wrappers to remain trivially copyable and standard layout.

## Dependencies

The header includes `TemplateExtras.h`, MLIR `OpImplementation.h`, LLVM `EnumeratedArray`, `SmallBitVector`, `StringMap`, and forward-compatibility helpers. It forward-declares `DimLvlExpr` to avoid a circular dependency with `DimLvlMap.h`.

## Integration Points

`DimLvlMapParser` uses `VarEnv` and `VarInfo` to parse encoding-map assembly. `DimLvlMap` uses `Ranks` and `VarSet` for well-formedness and elision decisions. `Var` conversions from `AffineSymbolExpr` and `AffineDimExpr` bridge MLIR affine syntax with sparse tensor's own dimension/level namespaces.

## Risks

The numeric enum values for `VarKind` are intentionally non-canonical and feed into compact storage and `toChar`; external code should not depend on their ordering. `VarInfo` references can dangle if `VarEnv` mutates its `SmallVector`, as noted in the header. `VarSet` operations have stricter OOB behavior for mutation than for `contains()`, so validation ordering matters.

## Test/build signals

Compilation with the zero-cost `static_assert`s is a structural signal. Parser tests for variable forward use, duplicate definitions, wrong-kind name reuse, implicit variables, and rank validation exercise most behavior declared here.
