# Research: sources/yasm/libyasm/bitvect.h

## Purpose

`bitvect.h` defines the public interface for YASM's embedded BitVector library. It exposes fixed-width unsigned/signed type aliases, boolean and error-code definitions, allocation APIs, conversion APIs, arithmetic APIs, set APIs, and boolean matrix APIs.

## Important APIs and Data Structures

- Type aliases include `N_*` unsigned types, `Z_*` signed types, pointer aliases such as `wordptr`, and `listptr` for arrays of bit-vector pointers.
- `boolean` is defined for C and C++ compatibility, with `TRUE` and `FALSE` fallbacks.
- `ErrCode` enumerates operational outcomes: `ErrCode_Ok`, platform setup failures, allocation failure, index/order/size/parse/overflow errors, operand aliasing, invalid exponent, and division by zero.
- Lifecycle APIs include `BitVector_Boot()`, `BitVector_Shutdown()`, `BitVector_Create()`, `BitVector_Resize()`, `BitVector_Destroy()`, and list variants.
- Data APIs cover copy/fill/flip, interval operations, bit operations, shifts/rotates, insert/delete, string and block conversion, word/chunk access, arithmetic, set operations, and matrix operations.
- `BitVector_from_Dec_static_data` is an opaque scratch object for repeated decimal parsing.

## Control Flow

Users are expected to initialize the library with `BitVector_Boot()` before using vector operations, create vectors by logical bit width, perform operations through `wordptr` handles, and release vectors or generated strings with the matching destroy/dispose APIs. Many APIs operate in-place on output vector arguments. Arithmetic and parsing functions report errors with `ErrCode`, while simpler mutation functions often return `void` or carry/borrow booleans.

## Dependencies

The header is mostly standalone but relies on standard C/C++ type availability and the `YASM_LIB_DECL` export macro. Its implementation depends on `bitvect.c`; consumers also need the YASM allocator/runtime to be initialized because the implementation uses YASM memory hooks.

## Integration Points

`bitvect.h` is included by consumers needing arbitrary-width bit manipulation, notably YASM integer code and the `bitvect_test.c` test. It presents a C ABI-like surface, so it can be used by C or C++ translation units. The APIs also define the ownership contract for strings returned by `BitVector_to_*()` and `BitVector_Block_Read()`.

## Risks

The API uses raw pointer handles with hidden metadata, so type safety is weak and misuse is easy. Some functions require equal bit widths or distinct operands, but enforcement differs by function. The header exposes old-style names that may conflict if included broadly, despite custom type prefixes. The extensive license and version-history block is embedded directly in the header, which can affect downstream license scanning and generated documentation.

## Test and Build Signals

Build signals include clean inclusion from both C and C++ files and no duplicate boolean/type macro conflicts. Runtime signals come from constructor/destructor tests, conversion round trips, arithmetic error-code checks, set/matrix operations, and leak checks around `BitVector_Boot()`/`BitVector_Shutdown()` and generated string disposal.
