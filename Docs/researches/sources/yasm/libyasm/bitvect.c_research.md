# Research: sources/yasm/libyasm/bitvect.c

## Purpose

`bitvect.c` is the implementation of a general-purpose bit-vector library used by YASM for fixed-width integer and set-like operations. It supports machine-word self-configuration, allocation, resizing, bit/interval manipulation, string conversions, arithmetic, set operations, and boolean matrix operations.

## Important APIs and Data Structures

- Public APIs are declared in `bitvect.h`; the concrete vector representation is a `wordptr` pointing after three hidden words.
- Hidden metadata is accessed by `bits_(addr)`, `size_(addr)`, and `mask_(addr)`, storing logical bit count, word count, and the mask for valid bits in the final word.
- Global configuration values include `BITS`, `MODMASK`, `LOGBITS`, `FACTOR`, `LSB`, `MSB`, `LONGBITS`, `LOG10`, `EXP10`, and `BITMASKTAB`.
- `BitVector_Boot()` initializes machine-dependent constants and the bit-mask table; `BitVector_Shutdown()` releases the table.
- Constructors and destructors include `BitVector_Create()`, `BitVector_Create_List()`, `BitVector_Resize()`, `BitVector_Shadow()`, `BitVector_Clone()`, `BitVector_Concat()`, `BitVector_Destroy()`, and `BitVector_Destroy_List()`.
- Operation groups include interval functions, bit shifts/rotates, arithmetic (`BitVector_Multiply()`, `BitVector_Divide()`, `BitVector_GCD*()`, `BitVector_Power()`), block/word/chunk access, `Set_*()` functions, and `Matrix_*()` functions.

## Control Flow

The library must be booted before use so it can validate word sizes, compute bit geometry, and allocate `BITMASKTAB`. Constructors allocate enough words for metadata plus payload and return a pointer to the payload. Most operations normalize unused high bits with the vector mask before comparisons, conversion, or signed interpretation.

Conversion functions traverse payload words in radix-specific chunks: hex/bin/oct parse or produce direct bit groups, while decimal conversion uses repeated division or preallocated scratch data in `BitVector_from_Dec_static_*()`. Arithmetic operations implement fixed-width two's-complement behavior: add/sub use `BitVector_compute()`, multiply normalizes signs and delegates to positive multiply, division normalizes signs and delegates to positive long division, and GCD routines reuse division and scratch vectors. Set and matrix operations reinterpret the same bit storage as sets or boolean matrices after validating bit dimensions.

## Dependencies

The implementation includes `util.h`, `coretype.h`, standard headers for character classification, limits, and strings, and `bitvect.h`. Memory is allocated with YASM's `yasm_xmalloc()` and released with `yasm_xfree()`, so allocation behavior is controlled by the core runtime hooks.

## Integration Points

`bitvect.c` backs all external `BitVector_*`, `Set_*`, and `Matrix_*` APIs declared in `bitvect.h`. In YASM, this library is commonly used underneath arbitrary-width integer handling and test code such as `sources/yasm/libyasm/tests/bitvect_test.c`. It integrates with the rest of libyasm mainly through allocator hooks and fixed-width integer consumers rather than through bytecode callbacks.

## Risks

`BitVector_Boot()` is documented as call-once; repeated calls leak the previous `BITMASKTAB`. Many operations silently do nothing when sizes do not match, while arithmetic functions usually return `ErrCode_Size`, so callers must know each API's error style. Hidden metadata means only pointers returned by this library are valid inputs; passing an interior or stack pointer corrupts metadata access. Several algorithms allocate scratch vectors and can return `ErrCode_Null`, `ErrCode_Same`, `ErrCode_Ovfl`, or `ErrCode_Zero`; callers must propagate these. Global state is not protected by locks, so boot/shutdown are not thread-safe lifecycle operations.

## Test and Build Signals

The primary build signal is successful compilation of `bitvect.c` with the platform's word sizes accepted by `BitVector_Boot()`. Runtime signals include `bitvect_test.c`, conversion round trips for hex/bin/oct/dec/enum, boundary tests for non-word-aligned bit sizes, signed arithmetic overflow cases, division by zero, in-place multiply/divide cases documented by the comments, set cardinality/min/max tests, and matrix transpose/closure tests.
