# Research: sources/mold/third-party/zlib/contrib/iostream3/zfstream.cc

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/iostream3/zfstream.cc`
- Purpose: implementation of a standard-compliant stream buffer and stream wrappers for gzip files.
- Important symbols: `gzfilebuf::open/attach/close`, `open_mode()` translating `std::ios_base::openmode` to zlib mode strings, `underflow()`/`overflow()` bridging streambuf reads and writes to `gzread`/`gzwrite`, and `setbuf()` toggling internal/external buffering.
- Dependencies/config: depends on `zfstream.h`, C string helpers, `BUFSIZ`, and zlib `gz*` functions including `gzsetparams`.
- Integration role: this is the core implementation behind `gzifstream` and `gzofstream`; it gives contrib users a closer analogue to `ifstream`/`ofstream` than the older iostream2 wrapper.
- Risks: no seeking/putback/read-write dual mode support; `overflow()` depends on careful pointer invariants and manual buffer management; close/sync error paths collapse to `NULL`/`failbit` without rich diagnostics.
- Study notes: “unbuffered” output is implemented by disabling the put area, but input still keeps a tiny buffer; `own_fd` and `own_buffer` separate file lifetime from buffer lifetime, which matters when attaching to existing descriptors.
