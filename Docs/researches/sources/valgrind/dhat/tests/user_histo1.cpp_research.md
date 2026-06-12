# Research: sources/valgrind/dhat/tests/user_histo1.cpp

## Purpose

`user_histo1.cpp` tests DHAT's user-requested histogram feature for heap blocks larger than the automatic histogram threshold. It also deliberately triggers warnings for too-small, stale, and too-large histogram requests.

## Important APIs/data structures

- `std::vector<uint8_t>` owns the heap buffer under test.
- `DHAT_HISTOGRAM_MEMORY(address)` requests DHAT histogram tracking for the block containing `address`.
- `std::mt19937` and uniform distributions generate deterministic indexed writes.

## Control flow

`main()` creates a 2000-byte vector, requests a histogram for `vec.data()`, and performs 20 deterministic random writes. It then resizes the vector down to 500 and calls `shrink_to_fit()`, making a subsequent histogram request too small for user histogram handling. It saves the old data pointer, resizes the vector to 100000 bytes, requests a histogram for the stale pointer to trigger an address-not-found warning, and requests a histogram for the new large buffer to trigger the too-large warning.

## Dependencies

The test depends on `dhat.h`, C++11 standard library containers/random, and `dh_main.c` enforcing `HISTOGRAM_SIZE_LIMIT` and `USER_HISTOGRAM_SIZE_LIMIT`. `Makefile.am` compiles it with `-std=c++11`.

## Integration points

The target is named `user_histo1` in `Makefile.am` and is expected to use `filter_user_histo` so unstable addresses are normalized and only warnings are compared.

## Risks

`std::vector` allocation/reallocation behavior is implementation-dependent but generally adequate for this test. `shrink_to_fit()` is non-binding in the C++ standard, so on an implementation that does not shrink, the warning sequence could differ. Random writes are deterministic because the seed is fixed.

## Test/build signals

Expected signals are successful compilation as C++11 and filtered warnings for ignored too-small histogram request, address-not-found request, and too-large request. A valid first histogram should record selected writes without warning.
