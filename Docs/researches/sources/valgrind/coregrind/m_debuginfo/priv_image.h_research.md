# Research: sources/valgrind/coregrind/m_debuginfo/priv_image.h

## Purpose

`priv_image.h` defines the private image-reading abstraction used by Valgrind's debuginfo readers. It hides whether debug bytes come from a local file, file descriptor, memory block, or debuginfo server, and exposes uniform offset, slice, cursor, string, primitive-read, compression, and CRC helpers.

## Important APIs/data structures

- `DiImage` is opaque and represents an abstract readable object image.
- `DiOffT` is a 64-bit image offset. `DiOffT_INVALID` is a sentinel and is usually not valid input to image functions.
- `ML_(img_from_local_file)`, `ML_(img_from_fd)`, `ML_(img_from_memory)`, and `ML_(img_from_di_server)` construct images from different backends.
- `ML_(img_size)`, `ML_(img_real_size)`, `ML_(img_valid)`, `ML_(img_get)`, and `ML_(img_get_some)` provide validated byte access.
- `ML_(img_strdup)`, `ML_(img_strcmp)`, `ML_(img_strcmp_c)`, `ML_(img_strcmp_n)`, and `ML_(img_strlen)` support string access inside images.
- `ML_(img_get_UChar)`, `ML_(img_get_UShort)`, `ML_(img_get_UInt)`, and `ML_(img_get_ULong)` read host-endian primitive values.
- `ML_(img_calc_gnu_debuglink_crc32)` computes GNU debuglink CRC close to the image backend, including remote-server cases.
- `ML_(img_mark_compressed_part)` records a compressed image region and returns a virtual offset for decompressed access.
- `DiCursor` pairs `DiImage*` with a current `DiOffT`; `DiSlice` describes an image subrange.
- Cursor helpers such as `ML_(cur_step_UChar)`, `ML_(cur_step_UInt)`, `ML_(cur_step_strdup)`, and `ML_(cur_minus)` are the low-level parser primitives used by DWARF and object readers.

## Control flow

The header itself is declarative, but it establishes the expected read flow: an object reader creates a `DiImage`, derives `DiSlice` objects for relevant sections, converts slices to `DiCursor`s, and then uses cursor read/step helpers to parse structured binary data. "Read" helpers leave cursor offsets unchanged; "step" helpers advance by the consumed size. Slices and cursors propagate invalid state through sentinel constructors, allowing callers to represent absent sections without inventing separate flags.

## Dependencies

This file includes `pub_core_basics.h` for core integer and address types and `priv_misc.h` for debuginfo allocation used by cursor duplication helpers. The inline helpers assume Valgrind assertions and libc wrappers such as `vg_assert` and `VG_(strlen)` are available through included core headers.

## Integration points

Every listed format reader takes `DiSlice` or uses `DiCursor` to parse section contents. `priv_readdwarf.h` and `priv_readdwarf3.h` expose DWARF entry points in terms of `DiSlice`. `priv_storage.h` uses `DiCursor` in `ML_(addStrFromCursor)`. `readdwarf.c` heavily relies on cursor stepping for DWARF length fields, LEB128s, line strings, encoded addresses, CIE/FDE records, and expressions.

## Risks

- Primitive reads are host-endian and host-word-size; comments explicitly note this depends on Valgrind not doing cross-architecture JIT/debug parsing.
- Many helpers assert rather than return failure when offsets are invalid, so malformed debug data must be bounds-checked before reaching these helpers.
- `cur_plus` accepts signed deltas but stores into unsigned `DiOffT`; underflow or overflow can become dangerous if callers do not validate.
- `cur_step_strdup` assumes a valid NUL-terminated image string and advances by `strlen + 1`.
- Compression support changes virtual image layout, so consumers must distinguish image size and real size where relevant.

## Test/build signals

Compile coverage should exercise all object readers that include this header. Runtime signals include successful loading of ELF, Mach-O, PDB, DWARF line, and CFI sections without assertion failures. Good targeted checks include malformed/truncated debug sections, compressed debug sections, remote debuginfo-server reads, GNU debuglink CRC validation, and 32-bit versus 64-bit host builds.
