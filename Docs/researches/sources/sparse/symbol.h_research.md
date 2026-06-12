# Research: sources/sparse/symbol.h

## Purpose
`symbol.h` defines Sparse's central symbol, type, namespace, modifier, and type-query interfaces.

## Important APIs/Data Structures
Key definitions include `enum namespace`, `enum type`, `enum keyword`, `struct context`, `struct ctype`, `struct decl_state`, `struct symbol_op`, and `struct symbol`. The `struct symbol` union covers macros, preprocessor handlers, labels, ordinary typed symbols, backend auxiliary state, and pseudo linkage. Modifier macros define storage classes, qualifiers, signedness, Sparse-specific attributes, and grouped masks.

## Control Flow
The header contains inline type predicates such as `valid_type()`, `get_base_type()`, `is_int_type()`, `is_enum_type()`, `is_signed_type()`, `is_ptr_type()`, `is_func_type()`, `is_array_type()`, `is_struct_type()`, `is_union_type()`, `is_float_type()`, `is_scalar_type()`, `is_integral_type()`, `is_extern_inline()`, `has_flexible_array()`, `get_sym_type()`, `extend_value()`, `lookup_keyword()`, and `combine_address_space()`.

## Dependencies
It includes `token.h` and `target.h`, and forward-declares or references parser, expression, scope, statement, entrypoint, and pseudo structures.

## Integration Points
Almost every Sparse compiler stage includes this header: parsing creates symbols, evaluation examines types, linearization reads symbol properties, target files modify global ctype pointers, and printers expose symbols to diagnostics.

## Risks
Because this header exposes many internals, changes to `struct symbol` or modifier masks have broad ABI-like impact inside the project. Inline predicates often unwrap only `SYM_NODE` and sometimes enum types, so callers must pass examined symbols where required. Address-space conflicts report diagnostics while mutating the target address-space pointer to `bad_address_space`.

## Test/Build Signals
Build signals include recompilation of most Sparse components. Functional tests should exercise type predicates, modifier propagation, address-space conflicts, builtin type globals, and namespace lookup behavior.
