# Research: sources/valgrind/memcheck/tests/realloc_size_zero_mismatch.cpp

## Purpose

`realloc_size_zero_mismatch.cpp` tests Memcheck's mismatched allocator diagnostics around zero-size `realloc` when C++ `new[]`/`delete[]` are mixed with C `realloc`.

## Important APIs and Data Structures

The program uses `new char[1024]`, `std::realloc`, `delete []`, `errno`, `std::cout`, and `perror`. It also tests `realloc(NULL, 0)` through volatile `ptr` and `size` variables.

## Control Flow

`main` allocates an array with `new[]`, calls `realloc(p, 0)` on it, prints nullness and errno, then calls `delete[] p`. It repeats a zero-size realloc from a null pointer and then calls `delete[]` on that result.

## Dependencies

It depends on C++ headers `iostream`, `cstdlib`, `cstdio`, and `cerrno`, plus Memcheck's C/C++ allocation-family tracking at runtime.

## Integration Points

The file integrates with Memcheck's malloc/new/delete mismatch checker and zero-size realloc semantics. It checks that mismatch reports remain sensible even when `realloc` frees or returns a zero-size pointer.

## Risks

The code intentionally invokes mismatched allocation APIs, so normal C++ correctness rules are violated for test purposes. Platform-specific zero-size return behavior affects which subsequent delete path is reached.

## Test and Build Signals

Expected signals are stdout describing nullness and Memcheck diagnostics for allocation-family mismatches, without crashing or misclassifying the zero-size realloc cases.
