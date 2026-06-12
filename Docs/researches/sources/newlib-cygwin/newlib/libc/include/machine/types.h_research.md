# Research: sources/newlib-cygwin/newlib/libc/include/machine/types.h

## Purpose
This header supplies legacy BSD-style quad integer aliases when 64-bit internal integer support exists.

## Important APIs/data structures
When `___int64_t_defined` is set, it typedefs `u_quad_t` to `__uint64_t`, `quad_t` to `__int64_t`, and `qaddr_t` to `quad_t *`.

## Control flow
A single conditional block emits the typedefs only if the default type layer found a 64-bit integer type.

## Dependencies
It relies on internal integer typedefs and the `___int64_t_defined` marker from `machine/_default_types.h`, though it does not include that header itself.

## Integration points
BSD compatibility headers and RPC types can consume `quad_t` and `u_quad_t` for legacy APIs.

## Risks
This header assumes the including context already established `__int64_t` and `__uint64_t`. Direct inclusion without prior type setup may fail or expose no aliases.

## Test/build signals
Compile checks should include the normal system type headers and verify `sizeof(quad_t) == 8` on 64-bit-capable targets. No typedefs should appear when 64-bit support is absent.
