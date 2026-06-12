# Research: sources/valgrind/VEX/priv/main_util.h

## Purpose
`main_util.h` declares and partly inlines VEX's private utility services. It provides assertion macros, compiler prediction helpers, allocator interfaces, the fast inline allocation path, minimal printing/string prototypes, sign extension, and misaligned memory access declarations.

## Important APIs/Data Structures
- Macros include `NULL`, `LIKELY`, `UNLIKELY`, `CAST_TO_TYPEOF`, `offsetof`, `STATIC_ASSERT`, and `vassert`.
- Error functions are `vex_assert_fail`, `vpanic`, and `vfatal`.
- Formatting and string helpers are `vex_printf`, `vex_sprintf`, `vex_vsprintf`, `vex_streq`, `vex_strlen`, and `vex_bzero`.
- `vex_sx_to_64` sign-extends an `n`-bit value to 64 bits.
- `VexAllocMode` selects temporary or permanent arenas, with allocator management functions and exposed fast-path allocation pointers.
- `LibVEX_Alloc_inline` performs aligned bump allocation and optional inner redzone/mempool registration.

## Control Flow
Most functions are declarations, but `LibVEX_Alloc_inline` performs the critical fast path: compute alignment, advance `private_LibVEX_alloc_curr`, call `private_LibVEX_alloc_OOM` if the arena is full, optionally shift for inner redzones, and return the previous cursor. `vassert` evaluates expressions using branch prediction and calls `vex_assert_fail` on failure.

## Dependencies
This is intended to be the only VEX header that includes `<stdarg.h>`. It depends on `libvex_basictypes.h` and `libvex_inner.h`; when `ENABLE_INNER_CLIENT_REQUEST` is defined it also includes `memcheck/memcheck.h`.

## Integration Points
The header is included by nearly every private VEX module that needs allocation, assertions, tracing output, or basic helpers. `main_util.c` owns the backing arena state and function implementations. Translators and optimizers call `LibVEX_Alloc_inline` indirectly through public allocation helpers.

## Risks
The inline allocator depends on global cursors being initialized and on correct arena mode selection by callers. The alignment code intentionally avoids `long double`, so adding data types with stronger alignment requirements would require review. The `vassert` macro relies on `__PRETTY_FUNCTION__` outside MSVC-specific paths. Inner-redzone logic changes allocation size and must remain synchronized with arena sizing.

## Test/Build Signals
Builds should confirm this remains the only standard include point and that MSVC/GCC macro variants compile. Runtime signals include allocator alignment checks, assertion failure diagnostics with file/line/function, and redzone/mempool behavior under `ENABLE_INNER`.
