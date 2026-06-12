# Research: sources/valgrind/memcheck/tests/undef_malloc_args.c

## Purpose

`undef_malloc_args.c` checks Memcheck diagnostics when allocation-family functions receive undefined size or pointer arguments. It uses Valgrind client requests to deliberately mark otherwise valid variables as undefined before passing them to `malloc`, `realloc`, `free`, and `calloc`.

## Important APIs/Data Structures

- `VALGRIND_MAKE_MEM_UNDEFINED(&var, sizeof(var))` is used to poison scalar arguments and pointer variables.
- `def_size` starts as `1 << 20` and can change only through an impossible large-argc guard to keep it live.
- `p` and `new_p` are allocation pointers whose definedness is manipulated between calls.
- Disabled `#if 0` blocks show intended but inactive coverage for `memalign` and `valloc`.

## Control Flow

`main()` sets a default size, marks a local `size` undefined, and calls `malloc(size)`. It then marks `p` undefined and passes it to `realloc`, marks `new_p` undefined before another `realloc`, marks it undefined again before `free`, and finally marks `nmemb` undefined before `calloc(nmemb, def_size)` followed by `free`. The disabled block would similarly test undefined alignment and size arguments for alignment-specific allocators.

## Dependencies

The file depends on `<stdlib.h>` and `../memcheck.h` for Valgrind client requests. It assumes Memcheck tracks definedness of stack scalar variables and pointer variables passed into allocator wrappers.

## Integration Points

This test exercises Memcheck's allocation wrapper argument checking, not application data-structure behavior. Expected output should include undefined-value diagnostics at allocator call sites and should distinguish size argument undefinedness from pointer argument undefinedness.

## Risks

The program intentionally feeds undefined values to allocation APIs, so behavior outside Memcheck is undefined and could request very large allocations or invalid frees depending on actual bits. The default size is large enough to make allocator behavior nontrivial if the undefined value is ignored or partially defined. The `#if 0` block indicates incomplete coverage for deprecated or platform-dependent allocation APIs.

## Test/Build Signals

The source should build where Valgrind Memcheck headers are available. Under Memcheck, diagnostics should identify undefined arguments to `malloc`, `realloc`, `free`, and `calloc`. The program's normal exit status is zero if allocator calls do not abort, but the meaningful signal is the expected sequence of Memcheck argument-value errors.
