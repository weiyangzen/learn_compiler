# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinDialect.td

## Purpose
`BuiltinDialect.td` is the TableGen dialect declaration for MLIR's `builtin` dialect. It establishes the dialect name, namespace, printer/parser policy, version state, and private registration hooks for builtin attributes, location attributes, and types.

## Important APIs/Data Structures
`Builtin_Dialect` has summary text, name `"builtin"`, C++ namespace `::mlir`, and disables default attribute and type printer/parser generation. Its extra class declaration adds `getVersion()` and `setVersion(std::optional<BuiltinDialectVersion>)`, private `registerAttributes`, `registerLocationAttributes`, and `registerTypes` methods, and an optional `BuiltinDialectVersion version` field.

## Control Flow
TableGen emits the dialect class declaration consumed by `BuiltinDialect.h`. The generated class stores optional version information and exposes methods used by bytecode loading or dialect initialization. Registration methods are implemented out of line and called during dialect initialization to add builtin attributes, locations, and types to the context.

## Dependencies
The file includes `mlir/IR/OpBase.td` and references `BuiltinDialectVersion`, which is declared in `BuiltinDialect.h`. Attribute, type, operation, and bytecode TableGen files include this dialect definition to attach their definitions to the builtin dialect.

## Integration Points
Every builtin attribute, location attribute, type, and operation definition depends on this dialect symbol. The disabled default printer/parser flags signal that builtin IR syntax is implemented by custom parser/printer code rather than generic dialect assembly alone. Bytecode integration uses the version accessors.

## Risks
Changing the dialect name or namespace would affect textual IR, generated C++ names, and downstream dialect references. Forgetting to update private registration functions when adding builtin constructs can produce parse failures or unavailable types/attributes. Custom printer/parser policy means generated defaults will not automatically cover new syntax.

## Test/Build Signals
Build signals include successful TableGen generation of `BuiltinDialect.h.inc` and compilation of dialect initialization. Tests should load the dialect, parse and print builtin type/attribute syntax, verify bytecode version storage, and ensure newly added builtin constructs are registered through the private registration hooks.
