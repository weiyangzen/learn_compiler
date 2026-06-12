# Research: sources/llvm-project/orc-rt/unittests/SimpleSymbolTableTest.cpp

## Purpose
Tests `orc_rt::SimpleSymbolTable` behavior for empty state, unique insertion, duplicate handling, const pointer insertion, lookup, and iteration.

## Important APIs/data structures
Uses `SimpleSymbolTable`, `addUnique`, `empty`, `size`, `begin`, `end`, `count`, and `at`. Symbol inputs are arrays of `std::pair<const char *, void *>` or `std::pair<const char *, const void *>`.

## Control flow
Tests add symbols in one or multiple calls, verify lookups map names to the original addresses, reject duplicate names with different addresses, allow repeated insertion of the same name/address, and ensure duplicate insertion is all-or-nothing. Iteration collects names into a `std::set` for order-independent validation.

## Dependencies
Depends on `orc-rt/SimpleSymbolTable.h`, GoogleTest, strings, and sets.

## Integration points
`SimpleSymbolTable` is used by ORC runtime bootstrap and controller-interface registration, including memory-map SPS interface tests.

## Risks
Duplicate rejection must not partially mutate the table. Pointer constness is erased for storage/lookup, so address equality semantics matter.

## Test/build signals
Passing confirms symbol registration is deterministic, duplicate diagnostics mention conflicting names, and existing entries are preserved after failed insertion.
