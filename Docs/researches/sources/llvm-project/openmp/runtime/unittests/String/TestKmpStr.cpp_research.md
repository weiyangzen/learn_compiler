# Research: sources/llvm-project/openmp/runtime/unittests/String/TestKmpStr.cpp

## Purpose

unit-test libomp string helper functions in `kmp_str.h`.

## Important APIs and Data Structures

`kmp_str_buf_t`, `kmp_str_fname_t`, `__kmp_str_buf_*`, `__kmp_basic_str_to_int()`, `__kmp_str_match*()`, `__kmp_str_replace()`, `__kmp_str_split()`, `__kmp_str_format()`, `__kmp_str_to_size()`, `__kmp_str_to_uint()`, and gtest `TEST()` cases. Declared functions/classes/tests include `KmpStrTest::BufferInit`, `KmpStrTest::BufferClear`, `KmpStrTest::BufferPrint`, `KmpStrTest::BufferCat`, `KmpStrTest::BufferReserve`, `KmpStrTest::BasicStrToInt`, `KmpStrTest::BasicStrToIntInvalid`, `KmpStrTest::StrMatch`, `KmpStrTest::StrContains`, `KmpStrTest::MatchBool`, `KmpStrTest::MatchBoolInvalid`, `KmpStrTest::StrReplace`, `KmpStrTest::StrSplit`, `KmpStrTest::FileNameInit`, `KmpStrTest::StrFormat`, `KmpStrTest::BufferCatBuf`.

## Control Flow

Each gtest case constructs a small input, calls one string utility, and checks exact string, size, pointer, or parsed numeric results. Buffer tests initialize/free runtime buffers; parser tests cover valid and invalid forms.

## Dependencies

Includes: `"kmp_str.h"`, `"gtest/gtest.h"`, `<cstring>`.

## Integration Points

Registered by `runtime/unittests/String/CMakeLists.txt` through the parent `add_openmp_unittest()` helper and linked against `omp_testing`.

## Risks

The tests encode current parser quirks such as prefix matching for booleans. Changing `kmp_str.h` semantics requires updating expected behavior deliberately.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
