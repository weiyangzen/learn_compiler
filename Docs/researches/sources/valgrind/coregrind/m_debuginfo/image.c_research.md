# Research: sources/valgrind/coregrind/m_debuginfo/image.c

## Purpose

`image.c` implements `DiImage`, the debuginfo reader's file-image abstraction. It presents local files, existing file descriptors, in-memory images, and remote debuginfo-server files through one byte-addressed API. It adds an 8 MB pseudo-LRU cache, tracks virtual offsets for decompressed ELF compressed sections, handles remote protocol transactions, and provides helpers for string, integer, and CRC reads.

## Important APIs and Data Structures

- `DiImage`: source descriptor, virtual image size, real file size, cache-entry array, and compressed-slice table.
- `Source`: identifies either a local source (`fd` or memory pointer) or remote debuginfo-server source (`fd` socket plus `session_id`).
- `CEnt`: cache entry with source flag, file/virtual offset, allocated size, used byte count, and flexible data buffer.
- `CSlc`: compressed-slice metadata mapping a virtual decompressed range (`offD`, `szD`) to a real compressed range (`offC`, `szC`) and compression type.
- `Frame`: remote protocol frame used by debuginfo server transactions.
- Constructors: `ML_(img_from_local_file)`, `ML_(img_from_fd)`, `ML_(img_from_memory)`, and `ML_(img_from_di_server)`.
- Lifetime: `ML_(img_done)` closes the source and frees the image; `ML_(img_free)` frees image storage without source-specific protocol shutdown.
- Size and validation: `ML_(img_size)`, `ML_(img_real_size)`, `ML_(img_valid)`, and internal `ensure_valid`.
- Reads: `ML_(img_get)`, `ML_(img_get_some)`, `ML_(img_get_UChar)`, `ML_(img_get_UShort)`, `ML_(img_get_UInt)`, `ML_(img_get_ULong)`.
- String helpers: `ML_(img_strlen)`, `ML_(img_strdup)`, `ML_(img_strcmp)`, `ML_(img_strcmp_c)`, and `ML_(img_strcmp_n)`.
- Compression support: `ML_(img_mark_compressed_part)` appends virtual decompressed data to the logical image.
- Checksum: `ML_(img_calc_gnu_debuglink_crc32)` computes GNU debuglink CRC locally or requests it remotely.

## Control Flow

Image creation validates source size, allocates a zeroed `DiImage`, records source identity and size, and preloads cache entry zero with the first file block. That preload is a hot-path optimization: `get()` can assume `ces[0]` exists and first check only whether the requested byte is inside it.

For ordinary reads, `ML_(img_get)` and `ML_(img_get_some)` validate the requested range and call `get()`. The fast path reads directly from cache slot zero. The slow path scans the remaining cache entries, promotes hits to the front, or allocates/recycles an entry. Local cache fills use memory copying for memory-backed images or `VG_(pread)` for file descriptors, temporarily clearing `O_DIRECT` when necessary. Remote cache fills send a `READ` frame to the debuginfo server, validate the `RDOK` response, and decompress LZO payloads into the cache.

Compressed ELF slices extend `img->size` beyond `img->real_size`. When `get_slowcase` sees an offset inside a `CSlc`, it first reads the compressed bytes from the real image into a temporary buffer through `ML_(img_get_some)`, then allocates or recycles a cache entry sized to the decompressed slice and inflates it with zlib/miniz or Zstandard. Decompressed entries are marked `fromC` and the cache tries to avoid evicting them because reconstructing them is expensive.

Remote images use a framed protocol. `do_transaction` writes Adler-checked little-endian frames, reads the reply, validates length and checksum, and returns a caller-owned `Frame`. `ML_(img_from_di_server)` connects, sets blocking mode and `TCP_NODELAY`, verifies the server version using `VERS`, opens the target file with `OPEN`, and stores the returned session id and remote size.

Range failures call `ensure_valid_failed`, print the offending image and range, and terminate through `give_up__image_overrun`; remote communication failures similarly terminate through `give_up__comms_lost`.

## Dependencies

The file uses Valgrind core wrappers for file descriptors, sockets, `pread`, `fcntl`, stat, memory allocation, assertions, printing, timing, checksums, and process exit. It includes `priv_image.h` as its interface and `priv_misc.h` for debuginfo allocation helpers.

Compression dependencies are embedded or linked through `minilzo.h` plus `minilzo-inl.c` for remote LZO payloads, `tinfl.c` for zlib-format compressed sections, and `zstd.h` for Zstandard compressed sections.

## Integration Points

- ELF/Mach-O/PDB readers can treat different image sources uniformly through `ML_(img_get*)`, string helpers, size helpers, and CRC helpers.
- `ML_(img_mark_compressed_part)` is the bridge from object-format readers that discover compressed debug sections to the image layer that exposes decompressed bytes at virtual offsets.
- `auxprogs/valgrind-di-server` is the expected remote peer. The hard-coded version string and frame tags (`VERS`, `VEOK`, `OPEN`, `OPOK`, `READ`, `RDOK`, `CRC3`, `CROK`, `FAIL`) define the protocol coupling.
- GNU debuglink handling depends on `ML_(img_calc_gnu_debuglink_crc32)` matching binutils CRC behavior.
- Darwin shared-cache handling can use `ML_(img_from_memory)` to read already-mapped image bytes without changing callers that expect `DiImage`.

## Risks

- `ensure_valid` treats invalid reads as unrecoverable and exits Valgrind. Any caller that computes a bad offset from malformed debug data can terminate the run.
- Remote transaction failure paths are intentionally fatal after an established image because recovery is considered too difficult.
- Cache management is subtle around compressed slices because `get_slowcase` can recurse through `ML_(img_get_some)` while loading compressed bytes. The implementation avoids carrying stale cache indexes across that call.
- Zlib and Zstandard decompression results are checked with assertions. In non-asserting builds, behavior around failed or short decompression should be reviewed carefully.
- `ML_(img_valid)` checks `offset + size <= img->size`; unsigned overflow assumptions matter for hostile or corrupted sizes.
- `ML_(img_free)` has a sanity-check loop that starts after freeing used entries and then loops while `i < img->ces_used`; because `i` already equals `ces_used`, it does not check the unused tail.
- `ML_(img_from_fd)` does not own or duplicate the descriptor distinction beyond storing it; `ML_(img_done)` will close it, so ownership conventions must be respected by callers.
- The remote protocol uses small fixed maximum frame length for replies and LZO for READ payloads; server/client version drift would break image loading.

## Test/Build Signals

- Successful builds must resolve minilzo, tinfl, and zstd symbols, including the final inclusion of `minilzo-inl.c`.
- Cache invariants are checked by `is_sane_CEnt` after allocation, fill, and decompression. Debug/assert builds should catch offset, size, and `fromC` state mistakes.
- Local image tests should cover zero-size rejection, normal file reads, memory-backed reads, `O_DIRECT` descriptors where available, string helpers, integer helpers, and CRC generation.
- Compressed-section tests should exercise both `ELFCOMPRESS_ZLIB` and `ELFCOMPRESS_ZSTD`, virtual offsets above `real_size`, cache reuse, and repeated reads from decompressed slices.
- Remote tests should cover version mismatch, failed `OPEN`, `READ` success, checksum mismatch, `FAIL` frames, and remote CRC behavior.
