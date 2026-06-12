# Research: sources/newlib-cygwin/newlib/libc/include/stdatomic.h

## Purpose
This header implements the C11 atomic API surface for supported compilers using Clang C11 atomics, GCC `__atomic` builtins, or older GCC `__sync` fallbacks.

## Important APIs/data structures
It defines lock-free macros, `memory_order`, `atomic_*` typedefs for scalar and integer families, explicit and default atomic operation macros, `atomic_flag`, and `ATOMIC_FLAG_INIT`. It provides inline fences and flag test/clear helpers.

## Control flow
Compiler detection selects `__CLANG_ATOMICS`, `__GNUC_ATOMICS`, or `__SYNC_ATOMICS`, otherwise errors. Operation macros map to the selected builtin family. Non-kernel builds get convenience seq-cst wrappers.

## Dependencies
It includes `<sys/cdefs.h>` and `<sys/_types.h>`, relying on internal integer, pointer, size, ptrdiff, and wchar typedefs.

## Integration points
Any C11 code using atomics consumes this header. It depends on the type layer established by Newlib and on compiler builtin ABI behavior.

## Risks
The `__sync` fallback has weaker expressiveness and uses wrapper storage assumptions. Atomic typedef layout and lock-free reporting must match compiler expectations, or ABI and correctness can break.

## Test/build signals
Compile with Clang, modern GCC, and fallback-capable GCC profiles where possible. Runtime/thread tests should cover compare-exchange, fetch operations, fences, lock-free checks, and `atomic_flag`.
