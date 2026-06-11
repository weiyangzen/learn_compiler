# Research: sources/mold/src/archive-file.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/archive-file.cc`
- Purpose: archive reader for `.a` files, supporting both regular (“fat”) and thin archives.
- Important symbols: `ArHdr` with `is_strtab`, `is_symtab`, `read_name`; `read_thin_archive_members`, `read_fat_archive_members`, `read_archive_members`.
- Dependencies/config: uses `MappedFile`, `must_open_file`, `slice`, `path_dirname`, archive magic strings `!<arch>\n` and `!<thin>\n`; templated so callers get target-specific `Context<E>` error reporting.
- Integration role: turns an archive into a list of `MappedFile*` members; thin archives resolve external member paths and remember `thin_parent`, while fat archives slice member contents out of the archive blob.
- Risks: trusts classic `ar` header fields via `atoi`/`atol`; thin archives require long-filename encodings and fatal otherwise; special members like symbol tables are recognized by magic names and skipped.
- Study notes: the implementation is intentionally simple because symbol-resolution policy lives elsewhere; this file only materializes members.
