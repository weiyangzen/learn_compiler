# Research: sources/mold/third-party/zlib/contrib/minizip/mztools.c

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/mztools.c`
- Purpose: extra utility implementation centered on `unzRepair`, which reconstructs a missing central directory from sequential local file headers.
- Important symbols: `READ_*`/`WRITE_*` endian macros and `unzRepair(const char* file, const char* fileOut, const char* fileOutTmp, ...)`.
- Dependencies/config: uses raw stdio plus `zlib.h`/`unzip.h`; does not depend on the higher-level `unz*` traversal API for repair.
- Integration role: auxiliary recovery tool/library function for damaged ZIP files where file entries are still present but the central directory is gone.
- Risks: recovery logic only understands classic local headers and writes classic EOCD records; large entries are fully loaded into memory with `malloc(dataSize)`; Zip64 metadata and comments are not reconstructed here.
- Study notes: it is essentially a structural copier that rebuilds central-directory records from local-header metadata, not a validator or decompressor.
