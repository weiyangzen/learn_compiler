# Research: sources/valgrind/memcheck/tests/leak_cpp_interior.cpp

## Purpose
- Memcheck leak-classification regression source for `leak_cpp_interior`, constructing allocation graphs with intentional reachability patterns.
- File type: C++ test source; approximate size: 175 lines.

## Important APIs/Data Structures
- Headers: `inttypes.h`, `stdio.h`, `unistd.h`, `stdint.h`, `stdlib.h`, `string`, `sstream`, `../memcheck.h`, `leak.h`.
- Functions/entry points: `~MyClass`, `wrap64_malloc`, `wrap64_free`, `doit`, `main`.
- Macros/constants: `_GLIBCXX_USE_CXX11_ABI`, `__STDC_FORMAT_MACROS`.
- Data structures: `Ae`, `Be`, `Ce`, `A`, `B`, `C`.
- External APIs exercised: `malloc`, `free`, `delete`, `VALGRIND_*`.

## Control Flow
- `main` drives the test setup, invokes the target libc/kernel operation, checks return values or diagnostics, and exits with testsuite-visible status.
- Notable flow features: branches on syscall return values.

## Dependencies
- system/local headers: `inttypes.h`, `stdio.h`, `unistd.h`, `stdint.h`, `stdlib.h`, `string`, `sstream`, `../memcheck.h`, `leak.h`.
- Valgrind public client-request headers/macros.
- C++ runtime allocation/exception/iostream support where used.

## Integration Points
- shared Memcheck regression directory.
- shared leak-test allocation graph helpers.
- Integrated as a small executable whose behavior is observed under Memcheck by the testsuite harness.

## Risks
- allocator diagnostics are sensitive to Memcheck wrapper semantics and compiler/runtime changes.

## Test/Build Signals
- compiled as a standalone Memcheck regression executable by the testsuite.
- contains Valgrind client requests or runtime checks.
- emits stderr diagnostics that the harness may compare or filter.
- emits stdout that may be compared against expected output.
- expected-output and `.vgtest` files are intentionally not analyzed for this work item.
