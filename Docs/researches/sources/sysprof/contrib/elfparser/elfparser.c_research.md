# Research: sources/sysprof/contrib/elfparser/elfparser.c

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/contrib/elfparser/elfparser.c`
- Purpose: lightweight ELF reader for symbol lookup, build-id/debuglink extraction, `.eh_frame` access, CRC32, and demangling support for Sysprof symbolization.
- Key symbols/config: opaque `ElfParser`, `ElfSym`, `Section`; macro-based field accessors (`GET_FIELD`, `MAKE_*_ACCESSOR`) for 32/64-bit ELF; lazy symbol-table loading via `read_symbols()`; `elf_demangle()` tries Rust first, then C++, else returns original name.
- Dependencies/integration: depends on GLib, `GMappedFile`, ELF headers, `madvise()`, and internal Rust/C++ demanglers; container-aware file opening rewrites paths through `/var/run/host`; integrates with downstream unwinding/symbol resolution by returning text-relative symbol addresses.
- Risks/study notes: explicitly assumes host endianness and does very limited bounds/error validation, so malformed ELF input could be risky; symbol lookup only indexes `.text` `STT_FUNC` symbols from `.symtab`/`.dynsym`; `do_lookup()` is recursive binary search over sorted addresses, then size/text-range filters refine hits.
