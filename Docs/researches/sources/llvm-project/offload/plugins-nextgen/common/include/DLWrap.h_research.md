# Research: sources/llvm-project/offload/plugins-nextgen/common/include/DLWrap.h

## Purpose
`DLWrap.h` is a macro framework for generating thin function wrappers around symbols resolved from a dynamically loaded library. It lets plugin-related code expose normal C/C++ function symbols while deferring their implementation pointer lookup to a small `dlwrap` symbol table supplied by the including translation unit.

## Important APIs/Data Structures
- `DLWRAP(SYMBOL, ARITY)` emits a public wrapper function for `SYMBOL`.
- `DLWRAP_INTERNAL(SYMBOL, ARITY)` emits a `static dlwrap_SYMBOL` wrapper for call sites that need an internal function name.
- `DLWRAP_INITIALIZE()` declares `dlwrap::size`, `dlwrap::symbol`, and `dlwrap::pointer`.
- `DLWRAP_FINALIZE()` defines the symbol-name array and function-pointer storage.
- `dlwrap::trait<R (*)(Ts...)>` extracts return type, argument types, arity, and function pointer type from an existing function declaration.
- `dlwrap::type::count` and `dlwrap::type::symbol<ID>` use template specialization and line-number bookkeeping to assign compile-time symbol IDs.
- `DLWRAP_INSTANTIATE_0` through `DLWRAP_INSTANTIATE_12` generate typed forwarding functions for supported arities.

## Control Flow
The including source declares the target API prototypes, calls `DLWRAP_INITIALIZE`, and then invokes `DLWRAP` or `DLWRAP_INTERNAL` once per symbol. Each wrapper increments the compile-time symbol count, records a stringified symbol name, creates a trait object that loads the cached `void *` from `dlwrap::pointer(Index)`, casts it to the original function pointer type, and forwards all arguments. `DLWRAP_FINALIZE` materializes the final symbol array and pointer array used by initialization code that performs `dlsym` lookups.

## Dependencies
- C++ standard library support for `std::array`, `std::tuple`, type traits, and index sequences.
- The including translation unit must define or include function declarations before wrapping them so `decltype(&SYMBOL)` is valid.
- External dynamic-loader code must populate the `void *` entries returned by `dlwrap::pointer`.

## Integration Points
- Intended for OpenMP/offload plugin dynamic library dependencies where static symbols should forward to runtime-resolved functions.
- The generated `dlwrap::symbol(i)` list is the natural integration point for `dlsym` initialization loops.
- Arity checking ties each macro invocation to the declared function signature at compile time.

## Risks
- Supported function arity is capped at 12; larger APIs require adding another instantiation macro.
- The ID mechanism depends on macro expansion line numbers and template specializations, so unusual macro nesting or duplicate expansion patterns can be fragile.
- Calling a wrapper before the corresponding pointer slot is initialized will reinterpret and call a null or stale function pointer.
- The wrappers handle ordinary function pointers, not overloaded functions or non-C function-like entities without unambiguous declarations.

## Test/Build Signals
- Compile-time failures include arity mismatches from `verboseAssert`, missing symbol declarations, and unsupported arity macro names.
- Runtime smoke tests should initialize pointer slots with known functions and verify wrapper forwarding for multiple arities.
- Dynamic dependency tests should check that every generated `dlwrap::symbol(i)` is resolved before plugin code calls the wrapper.
