# Research: sources/perfetto/src/base/temp_file.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/temp_file.cc`
Implements temp-file/temp-dir creation with per-OS temp directory selection, auto-unlink cleanup, and move semantics. Key symbols are `GetSysTempDir`, `TempFile::Create/CreateUnlinked/ReleaseFD/Unlink`, and `TempDir::Create`; dependencies include build flags, file utilities, and `string_utils` for suffix stripping. Risks/study points: Windows path generation uses `_mktemp_s` then `CreateFileA` for share flags, destructor cleanup is fatal-on-failure, and `ReleaseFD` also detaches path ownership by unlinking first.
