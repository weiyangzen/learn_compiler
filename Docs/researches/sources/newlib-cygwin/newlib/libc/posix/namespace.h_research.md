# Research: sources/newlib-cygwin/newlib/libc/posix/namespace.h

## Purpose
`namespace.h` remaps selected libc function names to hidden underscore-prefixed names while compiling internal POSIX sources, following FreeBSD-style namespace isolation.

## Important APIs/data structures
The header defines macros mapping names such as `close`, `execve`, `fcntl`, `fstat`, `open`, `read`, and many socket and pthread symbols to `_close`, `_execve`, `_fcntl`, `_fstat`, `_open`, `_read`, and similar hidden forms. It also maps diagnostic names `err` and `warn`.

## Control flow
There is no runtime control flow. Compile-time macro substitution changes which symbols included headers declare and which symbols source code calls until `un-namespace.h` reverses or stops the mapping.

## Dependencies
The header has only an include guard. It assumes sources include it before system headers that declare remapped functions and include `un-namespace.h` afterward when public names are needed again.

## Integration points
`collate.c` uses this header around system includes. The pattern helps libc internals call syscall hooks or hidden implementations without accidentally binding to interposable public symbols.

## Risks
Macro namespace remapping is broad and can surprise code included after this header. Missing a corresponding un-namespace step can leak remapped names into later code. Adding a new internal syscall use may require adding it here or moving a disabled mapping out of the `#if 0` block.

## Test/build signals
Build signals are absence of prototype mismatches and correct symbol references in object files. Inspection should show internal calls binding to underscore-prefixed hooks where intended.
