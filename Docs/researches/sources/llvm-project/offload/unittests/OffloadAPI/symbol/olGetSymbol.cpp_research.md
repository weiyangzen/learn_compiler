# Research: sources/llvm-project/offload/unittests/OffloadAPI/symbol/olGetSymbol.cpp

## Purpose
This file tests symbol lookup for Offload API programs. It covers kernel symbols and global-variable symbols, including pointer stability and invalid argument behavior.

## Important APIs/Data Structures
`olGetSymbolKernelTest` uses `OffloadProgramTest` for the default program containing kernel `foo`. `olGetSymbolGlobalTest` extends `OffloadQueueTest`, loads a `global` device binary through `TestEnvironment::loadDeviceBinary`, creates an `ol_program_handle_t`, and destroys it in teardown. The API under test is `olGetSymbol(program, name, kind, out_symbol)`.

## Control Flow
Kernel tests resolve `foo`, resolve it twice to check stable identity, and test null program, null output pointer, invalid name, and invalid kind. Global tests create a program from the `global` binary and perform equivalent success, stable-pointer, null, and not-found checks for `OL_SYMBOL_KIND_GLOBAL_VARIABLE`.

## Dependencies
Dependencies include Offload test fixtures, `OffloadAPI.h`, LLVM `MemoryBuffer` via the fixture environment, and GoogleTest.

## Integration Points
The tests bridge program creation and symbol lookup. They validate that symbol handles are cached or canonicalized enough for repeated lookups to return the same pointer.

## Risks
It does not inspect symbol metadata or launch the resolved kernel/global. Global binary availability is required; missing test assets would fail setup rather than the lookup logic itself.

## Test/Build Signals
Passing signals correct lookup dispatch by symbol kind, stable handle identity, and expected Offload API error codes for malformed requests.
