# Research: sources/mold/third-party/zlib/contrib/untgz/untgz.c

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/untgz/untgz.c`
- Purpose: gzip-compressed tar lister/extractor with basic wildcard matching and metadata restoration.
- Important symbols: tar constants/types (`struct tar_header`, `union tar_buffer`), archive helpers `TGZfname()`, `getoct()`, `makedir()`, `tar()`, and attribute tracking via `struct attr_item`.
- Dependencies/config: uses `gzopen/gzread/gzclose` from zlib plus platform-specific filesystem/time APIs; `_WIN32` branches redefine `mkdir`, `access`, `chmod`, and use Win32 file time conversion.
- Integration role: example utility showing zlib `gz*` APIs applied to a higher-level container format rather than raw DEFLATE.
- Risks: pathname handling is permissive and does not sanitize traversal paths; GNU long-name support only accepts names that fit one tar block; `ExprMatch()` is ad hoc globbing, not regex despite the comment; many parse failures simply flip to `TGZ_INVALID`.
- Study notes: `tar()` interleaves tar-header parsing with gz block reads and delays chmod/mtime restoration until the end so directories can be created before metadata is finalized.
