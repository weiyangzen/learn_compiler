# Research: sources/llvm-project/offload/unittests/OffloadAPI/symbol/olGetSymbolInfo.cpp

## Purpose
This unit test validates `olGetSymbolInfo` property retrieval for kernel and global-variable symbols, including type-specific property restrictions and invalid argument handling.

## Important APIs/Data Structures
The fixtures are `OffloadKernelTest` and `OffloadGlobalTest`, which provide `Kernel` and `Global` symbol handles. The tested properties are `OL_SYMBOL_INFO_KIND`, `OL_SYMBOL_INFO_GLOBAL_VARIABLE_ADDRESS`, and `OL_SYMBOL_INFO_GLOBAL_VARIABLE_SIZE`.

## Control Flow
Kernel and global tests query `KIND` and compare it to the expected `ol_symbol_kind_t`. Global-only tests query address and size, expecting a non-null address and a 64-element `uint32_t` size. Kernel tests assert `OL_ERRC_SYMBOL_KIND` for global-only address and size properties. Additional cases validate null handle, invalid property enumeration, zero/small result buffers, and null output pointer.

## Dependencies
The file depends on Offload fixture setup that resolves usable kernel/global symbols, `OffloadAPI.h`, and GoogleTest.

## Integration Points
It complements `olGetSymbol` by checking metadata retrieval once a symbol handle exists. It also documents that global-only properties must reject kernel handles.

## Risks
The expected global size is hard-coded to the test binary's `global` symbol layout. If the fixture binary changes, this test must change with it.

## Test/Build Signals
Passing indicates property-size validation, null validation, symbol-kind validation, and global metadata reporting are all wired through the API.
