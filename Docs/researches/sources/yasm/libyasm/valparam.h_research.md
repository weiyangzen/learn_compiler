# Research: sources/yasm/libyasm/valparam.h

## Purpose
Public interface for directive value/parameter lists and directive-helper parsing.

## Important APIs/Data Structures
Defines `struct yasm_valparam`, `enum yasm_param_type`, `union yasm_param`, `STAILQ_HEAD yasm_valparamhead`, `struct yasm_directive`, `enum yasm_directive_flags`, and `typedef yasm_dir_help`. Declares constructors, converters, list operations/macros, printing, directive dispatch, and standard helper callbacks.

## Control Flow
The header establishes the ownership and type model: each pair may have an optional value side plus an ID/string/expression parameter. List macros initialize, append, and iterate STAILQ nodes. Directive helpers describe accepted qualifier names, whether they need parameters, target data offsets, and callback arguments.

## Dependencies
Depends on libyasm core types, queue macros available through included project headers, `uintptr_t`, `FILE`, and expression/symbol/object types declared elsewhere.

## Integration Points
Integrates parser modules, object-format directives, debug-format directives, and architecture directives through a common argument representation.

## Risks
Risks include ABI sensitivity because structs are exposed, macro/function dual definitions under `YASM_DOXYGEN`, and callers needing to obey ownership annotations.

## Test/Build Signals
Build signal is successful inclusion by directive implementations. Test signal is broad directive parsing behavior and clean destruction of valparam lists.
