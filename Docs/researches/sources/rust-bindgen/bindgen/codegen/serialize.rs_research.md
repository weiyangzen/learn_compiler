# Research: sources/rust-bindgen/bindgen/codegen/serialize.rs

## Purpose

This module serializes selected bindgen IR items back into C/C++ source text for static function wrapper generation. It is used when bindgen needs a companion C/C++ source file that exposes wrappers for internal/static functions.

## Important APIs and Data Structures

- `pub(super) trait CSerialize<'a>` defines `serialize(ctx, extra, stack, writer) -> Result<(), CodegenError>`.
- Implementations exist for `Item`, `Function`, `TypeId`, and `Type`.
- `get_loc(item)` formats an item source location for serialization errors.
- `serialize_args` writes function argument declarations.
- `serialize_sep` writes separator-delimited serialized elements.
- `WrapAsVariadic` from `codegen/mod.rs` tells function serialization to remove one `va_list` argument from the wrapper signature and forward a generated `va_list`.

## Control Flow

`Item::serialize` only accepts function items and delegates to `Function::serialize`; all other item kinds return `CodegenError::Serialize`.

`Function::serialize` validates that the IR function is a normal function, resolves its `FunctionSig`, rejects variadic signatures by assertion, builds argument names, optionally prunes a `va_list` argument for variadic wrapper emulation, serializes the return type, and writes a wrapper function body. Non-void functions emit `return` or a temporary `ret`; `WrapAsVariadic` paths emit `va_list ap`, `va_start`, insert `ap` into the forwarded argument list, call the original function, `va_end`, and return the result if needed.

`Type::serialize` recursively serializes C types. It handles void/nullptr, primitive ints and floats, complex floats, aliases, arrays, function types, resolved references, pointers, structs/unions, and enums. Pointer/function declarator ordering is managed through the mutable `stack` of suffix/pointer fragments.

## Dependencies

The module depends on `std::io::Write`, callback `IntKind`, IR items/types/functions/compounds, `ItemCanonicalName`, and `CodegenError`/`WrapAsVariadic` from the parent codegen module.

## Integration Points

`utils::serialize_items` in `codegen/mod.rs` calls `item.serialize` for each `(ItemId, Option<WrapAsVariadic>)` accumulated in `CodegenResult::items_to_serialize`. The output is written as a generated `.c` or `.cpp` source file alongside included input headers and inline header contents.

## Risks

- Serialization supports only a subset of bindgen IR. Unsupported item kinds, integer kinds, and type kinds produce `CodegenError::Serialize`.
- The function path asserts `!signature.is_variadic()`, so callers must filter true variadic functions before serialization.
- C declarator serialization is stack-based and easy to regress for nested pointers, arrays, and function pointer types.
- `WrapAsVariadic` uses `args.last().unwrap()` when creating `va_start`, relying on earlier filtering that only considers signatures with enough arguments.
- There is a duplicated phrase in the unsupported integer error message, which is harmless but indicates an easily overlooked diagnostics issue.

## Test/Build Signals

There are no local tests in this file. Signals are successful generation and compilation of static wrapper C/C++ files, correct `CodegenError` propagation to the main codegen entry point, and generated bindings tests for `--wrap-static-fns` and experimental variadic wrapper behavior.
