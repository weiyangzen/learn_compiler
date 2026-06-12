# Research: sources/newlib-cygwin/newlib/libc/include/rpc/types.h

## Purpose
This header defines RPC/XDR foundational scalar types and allocation helper macros.

## Important APIs/data structures
It typedefs `bool_t`, `enum_t`, `rpcprog_t`, `rpcvers_t`, `rpcproc_t`, `rpcprot_t`, `rpcport_t`, `rpc_inline_t`, and 64-bit `quad_t`/`u_quad_t` aliases. It defines `mem_alloc(bsize)` as zeroing allocation through `calloc` and `mem_free(ptr, bsize)` as `free(ptr)`.

## Control flow
There is no complex conditional flow in this file; it establishes fixed-width RPC aliases from standard integer types.

## Dependencies
It includes `<stdint.h>`, `<sys/types.h>`, and `<stddef.h>`.

## Integration points
`rpc/xdr.h` includes this header for all XDR scalar types. RPC protocol headers should use these aliases to keep wire-format declarations consistent.

## Risks
`mem_free` ignores its size parameter, which is compatibility behavior but can hide mismatches. RPC aliases must retain fixed widths because XDR wire encoding is size-sensitive.

## Test/build signals
Compile checks should validate alias sizes and successful inclusion before `rpc/xdr.h`. XDR serialization tests provide downstream validation.
