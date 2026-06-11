# Research: sources/mold/src/mapped-file-unix.cc

Source group: `group-007380-f6ec1af6feeb`
Grouped report: `Docs/researches/groups/group-007380-f6ec1af6feeb_research.md`

## `sources/mold/src/mapped-file-unix.cc`
- Purpose: Unix implementation of file opening and memory mapping for linker inputs.
- Important symbols/configuration: `open_file_impl`, `MappedFile::unmap`, `close_fd`, `reopen_fd`. Mapping uses `mmap(..., PROT_READ | PROT_WRITE, MAP_PRIVATE, ...)`.
- Dependencies: concrete implementation for the `MappedFile` abstraction declared in `mold.h`; uses POSIX `open`, `fstat`, `mmap`, `munmap`, `close`.
- Integration role: backs all input acquisition paths (`open_file`, `must_open_file`, archive slicing, linker scripts, LTO bitcode reads). `slice`/`parent` behavior in `MappedFile` makes unmap ownership important.
- Risks: `open_file_impl` can populate `error` after `fstat`/`mmap` failure but still returns an allocated `MappedFile`; callers rely on `open_file` immediately fataling on non-empty error. `PROT_WRITE` on a private map is intentional for in-place decoding/mutation, but worth remembering when tracing writes.
- Study notes: `MappedFile` lifetime is pool-managed elsewhere; child slices do not own mappings, so `parent` checks in `unmap` are essential.
