# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/FileSystem.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/FileSystem.h`
- Purpose: small `std::filesystem`-like compatibility shim for file status, directory checks, and file size.
- Important symbols/deps: `status()`, `is_regular_file()`, `is_directory()`, `file_size()`, plus platform-specific `file_status` typedef.
- Risks/study notes: regular-file checks are enforced before `file_size()` succeeds, so non-regular inputs surface as `ENOTSUP`. This is enough for pzstd’s limited IO policy without depending on C++17 filesystem.
