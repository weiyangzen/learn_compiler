# Research: sources/valgrind/coregrind/m_debuginfo/minilzo-inl.c

## Purpose

`minilzo-inl.c` embeds the miniLZO 2.06 implementation as an inline/compiled source for Valgrind debuginfo use. It provides the LZO1X compressor, normal decompressor, safe decompressor with overrun checks, version helpers, Adler-32 checksum support, memory/string fallbacks, pointer/alignment helpers, and configuration validation.

Valgrind marks the file for freestanding use with `LZO_CFG_FREESTANDING 1`, which removes dependence on normal libc in the most sensitive paths and routes operations through local LZO helper implementations where needed.

## Important APIs/Data Structures

- Public codec entry points:
  - `lzo1x_1_compress(src, src_len, dst, dst_len, wrkmem)`
  - `lzo1x_decompress(src, src_len, dst, dst_len, wrkmem)`
  - `lzo1x_decompress_safe(src, src_len, dst, dst_len, wrkmem)`
- Initialization/configuration:
  - `_lzo_config_check()`
  - `__lzo_init_v2(...)`
- Utility APIs:
  - `lzo_copyright()`
  - `lzo_version()`
  - `lzo_version_string()`
  - `lzo_version_date()`
  - `_lzo_version_string()`
  - `_lzo_version_date()`
  - `lzo_adler32(adler, buf, len)`
  - `lzo_memcmp`, `lzo_memcpy`, `lzo_memmove`, `lzo_memset`
- Pointer and alignment helpers:
  - `__lzo_ptr_linear(ptr)`
  - `__lzo_align_gap(ptr, size)`
  - `PTR_*`, `UA_GET*`, `UA_COPY*`, `pd(a,b)`
- Codec constants and dictionary structures:
  - Match classes `M1` through `M4`, markers `M1_MARKER` through `M4_MARKER`, maximum offsets such as `M2_MAX_OFFSET`, `M3_MAX_OFFSET`, and `M4_MAX_OFFSET`.
  - `lzo_dict_t`/`lzo_dict_p`, which are configured as integer dictionary entries for deterministic miniLZO compression in this file.
  - Hash macros such as `DINDEX`, `D_INDEX1`, `D_INDEX2`, `UPDATE_I`, and `GINDEX`.

## Control Flow

The top of the file configures miniLZO as freestanding, optionally defines internal platform macros, includes `minilzo.h`, verifies `MINILZO_VERSION == 0x2060`, and builds the local LZO configuration surface.

Utility flow follows: pointer linearization and alignment gap calculation, version/copyright strings, Adler-32 chunked checksum loops, local memory routines, bit-operation helpers, and `_lzo_config_check()` runtime validation of endian, unaligned-access, and bit-operation assumptions.

Compression flows through `lzo1x_1_compress()`, which processes input in chunks larger than 20 bytes. It clears dictionary work memory when deterministic mode is active, calls the internal `do_compress()`, emits any trailing literal run, then writes the LZO EOF marker. `do_compress()` scans input, hashes candidate byte sequences into the dictionary, tests candidate match positions, emits literal runs, then emits one of the LZO1X short, medium, or long match encodings based on match length and offset.

Decompression is generated twice from the same macro-driven body: once as `lzo1x_decompress()` and once as `lzo1x_decompress_safe()` after defining `LZO_TEST_OVERRUN`. The decoder alternates between literal runs and match tokens. It decodes match class from token ranges, computes the look-behind position, copies match bytes into output, copies the low two-bit literal tail after a match, and exits when the encoded EOF marker is found. The safe variant enables input, output, and look-behind checks that return `LZO_E_INPUT_OVERRUN`, `LZO_E_OUTPUT_OVERRUN`, or `LZO_E_LOOKBEHIND_OVERRUN`.

## Dependencies

The file includes `<limits.h>`, `<stddef.h>`, sometimes `<features.h>`, and conditionally compiler intrinsic headers. Its declared API and basic LZO types come from `minilzo.h`, which in turn includes `lzoconf.h`. Much of the platform support mirrors definitions from `lzodefs.h`. The implementation is sensitive to configuration macros such as `LZO_CFG_FREESTANDING`, `LZO_CFG_NO_UNALIGNED`, endian macros, compiler macros, and `MINILZO_CFG_SKIP_*` feature switches.

## Integration Points

- Implements the prototypes exported by `minilzo.h`.
- Uses `LZO1X_1_MEM_COMPRESS` sizing from the public header contract; callers must provide matching `wrkmem`.
- Returns LZO status codes such as `LZO_E_OK`, `LZO_E_ERROR`, `LZO_E_INPUT_OVERRUN`, `LZO_E_OUTPUT_OVERRUN`, `LZO_E_LOOKBEHIND_OVERRUN`, and `LZO_E_INPUT_NOT_CONSUMED`.
- Provides decompression behavior likely used when Valgrind reads compressed debug sections.
- Embeds version/configuration identity through `LZO_VERSION_STRING`, `LZO_VERSION_DATE`, and `LZO_INFO_STRING`.

## Risks

- The compressor and decoder rely on precise pointer arithmetic and token formats; small changes can corrupt streams or create out-of-bounds access.
- `lzo1x_decompress()` is less defensive than `lzo1x_decompress_safe()` unless the generated checks are enabled, so untrusted compressed input should use the safe API.
- Dictionary work memory size and initialization must match the header contract; wrong `wrkmem` can cause memory corruption.
- Fast unaligned loads and word copies depend on correct compile-time platform detection.
- The file contains duplicated/generated macro blocks and an embedded copy of portability logic, increasing the chance of configuration drift from standalone headers.
- Freestanding mode disables assertions and libc assumptions, so some bugs show up as codec failures rather than assertion failures.

## Test/Build Signals

Build signals include the version check against `MINILZO_VERSION`, compile-time type and size assertions, and successful `_lzo_config_check()`/`__lzo_init_v2()` results. Functional signals should include compression followed by safe decompression round-trips over empty, short, incompressible, highly repetitive, and large inputs; malformed-stream tests that trigger each safe decompressor error; and platform builds that exercise both unaligned fast paths and byte-copy fallbacks.
