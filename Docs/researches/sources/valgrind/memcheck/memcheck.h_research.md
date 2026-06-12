# Research: sources/valgrind/memcheck/memcheck.h

## Purpose
Public client header for Memcheck. It exposes the stable client-request ABI that lets client programs mark memory addressability/definedness, query V bits, force leak checks, count leak results, describe blocks, and suppress or restore address-error reporting for address ranges.

## Important APIs/Data Structures
`Vg_MemCheckClientRequest` is the key ABI enum and starts at `VG_USERREQ_TOOL_BASE('M','C')`; its warning explicitly forbids reordering or deleting values. The exported macros wrap `VALGRIND_DO_CLIENT_REQUEST_EXPR` or `VALGRIND_DO_CLIENT_REQUEST_STMT`: `VALGRIND_MAKE_MEM_NOACCESS`, `VALGRIND_MAKE_MEM_UNDEFINED`, `VALGRIND_MAKE_MEM_DEFINED`, `VALGRIND_MAKE_MEM_DEFINED_IF_ADDRESSABLE`, `VALGRIND_CHECK_MEM_IS_ADDRESSABLE`, `VALGRIND_CHECK_MEM_IS_DEFINED`, `VALGRIND_CHECK_VALUE_IS_DEFINED`, leak-check/count macros, `VALGRIND_GET_VBITS`, `VALGRIND_SET_VBITS`, and address-error reporting range toggles.

## Control Flow
There is no runtime control flow in the header; inclusion expands macros into Valgrind client requests. The request kind plus up to five request words are passed through `valgrind.h`, and Memcheck interprets them when the program runs under Valgrind. Leak-count macros use private unsigned long temporaries before assigning to caller lvalues.

## Dependencies
Depends directly on `valgrind.h` and on the Valgrind client-request mechanism. The file is intentionally BSD-licensed separately from most of Valgrind so applications can include it.

## Integration Points
This is the integration contract between application/test code and Memcheck internals. Many listed tests include it to create leak-check checkpoints, manipulate V bits, or force definedness checks.

## Risks
Changing enum order breaks ABI for already-compiled clients. Macro arguments can be evaluated in request contexts, so callers must pass stable addresses and lengths. `GET_VBITS`/`SET_VBITS` expose Memcheck metadata and can make tests fragile across changes in V-bit semantics.

## Test/Build Signals
Header-only; build signal is successful compilation of client tests including `../../memcheck.h` or `../memcheck.h`. Runtime signal is Valgrind recognizing these requests instead of returning the default non-Valgrind values.
