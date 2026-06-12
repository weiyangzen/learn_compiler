# Research: sources/valgrind/coregrind/m_debuginfo/minilzo.h

## Purpose

`minilzo.h` is the public miniLZO interface for the subset of LZO compiled into the debuginfo code. It declares version compatibility, required compression workspace sizing, and the three LZO1X codec entry points.

The header keeps callers independent from the large implementation file while still enforcing that the included LZO configuration matches miniLZO version 2.06.

## Important APIs/Data Structures

- Include guard: `__MINILZO_H`.
- Version constant: `MINILZO_VERSION 0x2060`.
- Configuration dependency: includes `lzoconf.h` after clearing `LZO_HAVE_CONFIG_H`.
- Version guard: rejects a mismatched `LZO_VERSION`.
- Workspace constants:
  - `LZO1X_1_MEM_COMPRESS ((lzo_uint32) (16384L * lzo_sizeof_dict_t))`
  - `LZO1X_MEM_COMPRESS`
  - `LZO1X_MEM_DECOMPRESS 0`
- Public functions:
  - `lzo1x_1_compress(const lzo_bytep src, lzo_uint src_len, lzo_bytep dst, lzo_uintp dst_len, lzo_voidp wrkmem)`
  - `lzo1x_decompress(const lzo_bytep src, lzo_uint src_len, lzo_bytep dst, lzo_uintp dst_len, lzo_voidp wrkmem)`
  - `lzo1x_decompress_safe(const lzo_bytep src, lzo_uint src_len, lzo_bytep dst, lzo_uintp dst_len, lzo_voidp wrkmem)`

## Control Flow

There is no runtime control flow. At preprocessing time the header rejects simultaneous full-LZO and miniLZO use, includes configuration, verifies the version, opens `extern "C"` when compiled as C++, and declares the codec functions.

The API-level data flow is simple: callers pass source and destination buffers plus a pointer to destination length storage. Compression additionally requires `wrkmem` sized according to `LZO1X_1_MEM_COMPRESS`; decompression declares `wrkmem` as unused and allows zero workspace.

## Dependencies

The header depends on `lzoconf.h` for LZO types (`lzo_bytep`, `lzo_uint`, `lzo_uintp`, `lzo_voidp`, `lzo_uint32`), `LZO_EXTERN`, `LZO_VERSION`, and `lzo_sizeof_dict_t`. It must be paired with the same miniLZO source version implemented in `minilzo-inl.c`.

## Integration Points

- Defines the ABI contract implemented by `minilzo-inl.c`.
- Gives debuginfo callers the memory contract needed before invoking compression.
- Uses C linkage for C++ compatibility.
- The safe decompressor is the correct integration point for compressed input whose validity is not already guaranteed.

## Risks

- Including this header with a full LZO configuration triggers an intentional error; build order matters.
- Version mismatch between `minilzo.h`, `lzoconf.h`, and `minilzo-inl.c` stops compilation.
- Compression callers must allocate exactly enough workspace; underallocation is not detectable at the prototype boundary.
- Decompression output buffer length must be initialized by the caller for safe decompression because the implementation uses it as output capacity.

## Test/Build Signals

Compile-time signals are the full-LZO exclusion check and `LZO_VERSION == MINILZO_VERSION`. Functional signals are successful calls into the three declared functions from a translation unit that includes this header, with round-trip compression/decompression and safe-decompression capacity/error tests.
