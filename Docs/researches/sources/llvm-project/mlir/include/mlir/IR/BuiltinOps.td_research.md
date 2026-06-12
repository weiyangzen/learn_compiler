# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinOps.td

## Purpose
`BuiltinOps.td` defines the operations required by MLIR's builtin dialect: the top-level `module` container and `unrealized_conversion_cast` used during type conversion. It supplies generated op declarations, assembly formats, traits, builders, folders, and verifier hooks.

## Important APIs/Data Structures
`Builtin_Op` is the base TableGen class attaching ops to `Builtin_Dialect`. `ModuleOp` has traits `AffineScope`, `IsolatedFromAbove`, `NoRegionArguments`, `SymbolTable`, `Symbol`, `OpAsmOpInterface`, and graph-region/no-terminator traits. It has optional `sym_name` and `sym_visibility` attributes and one sized body region. Extra declarations include `create`, `getName`, optional-symbol behavior, data layout accessors, target-system spec accessor, and default dialect `"builtin"`.

`UnrealizedConversionCastOp` is pure, accepts variadic operands of any type, produces variadic results of any type, has custom assembly from optional input list to output types, and declares folder and verifier support.

## Control Flow
TableGen generates C++ op classes from this file. `ModuleOp` assembly parses an optional symbol name, attribute dictionary, and body region; custom builders ensure the single region/block is well-formed because default builders are skipped. Verification checks module invariants out of line. `UnrealizedConversionCastOp` is created during conversions where source and target type systems temporarily coexist; folding can remove redundant casts when possible.

## Dependencies
The file includes builtin dialect, op assembly interface, region kind interface, symbol interfaces, cast interfaces, data layout interfaces, and side-effect interfaces TableGen definitions. Generated code depends on operation infrastructure, symbol table traits, data layout interfaces, and folding/verifier implementations.

## Integration Points
`ModuleOp` is the root operation for textual MLIR files, pass pipelines, symbol tables, and data-layout propagation. `UnrealizedConversionCastOp` integrates with dialect conversion and cast reconciliation utilities. The default dialect hook affects assembly printing inside modules.

## Risks
`ModuleOp` is isolated from above; allowing implicit captures would break pass and symbol assumptions. Its region has no terminator, so custom builders must maintain valid region structure. `UnrealizedConversionCastOp` has no execution semantics and should not survive lowering pipelines unless intentionally tolerated. Changes to assembly formats affect widespread parse/print tests.

## Test/Build Signals
Build signals include successful op TableGen generation and compilation of verifier/folder implementations. Tests should parse/print modules with and without symbols, verify isolation and body-region invariants, check data layout accessors, fold redundant unrealized casts, reject invalid cast arities/types where verifier requires, and ensure conversion pipelines erase or reconcile unrealized casts.
