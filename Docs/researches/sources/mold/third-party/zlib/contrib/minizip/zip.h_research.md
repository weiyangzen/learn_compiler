# Research: sources/mold/third-party/zlib/contrib/minizip/zip.h

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/zip.h`
- Purpose: public C API for ZIP archive writing in MiniZip, including raw mode, Zip64 entry creation, custom I/O backends, and optional encryption/compression tuning.
- Important symbols: opaque `zipFile`, `zip_fileinfo`, `tm_zip`, append mode constants, error codes, and the overload ladder from `zipOpen*` / `zipOpenNewFileInZip*` to `zipWriteInFileInZip()`, `zipCloseFileInZip*()`, and `zipClose()`.
- Dependencies/config: includes `zlib.h`, `ioapi.h`, and optionally `bzlib.h` behind `HAVE_BZIP2`; `STRICTZIP` changes `zipFile` from `voidp` to a distinct pointer type.
- Integration role: defines the ABI consumed by callers and mirrored by the Visual Studio `.def` files; the `_64` suffixed APIs expose Zip64-aware paths without replacing older names.
- Risks: API family is large and overlapping, so callers can easily choose a non-Zip64 variant incorrectly; comments explicitly warn that raw mode callers must strip existing Zip64 extra fields themselves before writing.
- Study notes: `zipOpenNewFileInZip4_64()` is the most feature-complete entry point; other open/write helpers are compatibility wrappers around it.
