# Research: sources/llvm-project/mlir/include/mlir/IR/OpAsmSupport.h

## Purpose
`OpAsmSupport.h` declares small C++ utilities shared by operation, dialect, type, and attribute assembly interfaces. It provides callback type aliases for setting printed names and an enum that describes alias selection behavior.

## Important APIs/Data Structures
- `OpAsmSetNameFn` is a `function_ref<void(StringRef)>` for assigning a single name.
- `OpAsmSetValueNameFn` is a `function_ref<void(Value, StringRef)>` for assigning a name to a value or result pack start.
- `OpAsmSetBlockNameFn` is a `function_ref<void(Block *, StringRef)>` for assigning a block label.
- `OpAsmAliasResult` has `NoAlias`, `OverridableAlias`, and `FinalAlias` outcomes for alias hooks.

## Control Flow
Assembly printers pass these callback types into generated or handwritten interface hooks. Implementations call the callback to request a name. Alias hooks return `NoAlias` to continue without an alias, `OverridableAlias` to provide a candidate that later hooks may replace, or `FinalAlias` to stop lookup and force the alias.

## Dependencies
The header includes `mlir/IR/Block.h` and `mlir/IR/Value.h`. It also relies on MLIR/LLVM support types such as `function_ref` and `StringRef`, transitively available through included MLIR headers.

## Integration Points
The typedefs are referenced by generated interfaces from `OpAsmInterface.td`. The alias enum is used by op/type/attr/dialect assembly interfaces and by the asm printer when resolving aliases. This header is the lightweight C++ contract that TableGen declarations and handwritten implementations share.

## Risks
Callbacks are borrowed `function_ref` objects, so implementations must not store them beyond the hook call. `OverridableAlias` can be superseded by later hooks, so dialects that require a specific alias must return `FinalAlias`. Name callbacks influence printed IR only; implementations should not rely on them for semantic state.

## Test/Build Signals
Compilation of generated assembly interface code validates these typedefs and enum names. Assembly tests should verify alias precedence and custom naming behavior through the higher-level interfaces that consume this support header.
