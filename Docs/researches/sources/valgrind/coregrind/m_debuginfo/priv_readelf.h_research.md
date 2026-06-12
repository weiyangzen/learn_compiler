# Research: sources/valgrind/coregrind/m_debuginfo/priv_readelf.h

## Purpose

`priv_readelf.h` declares the ELF object and debug-information reader interface for the debuginfo subsystem. It separates object loading, lazy debug-section loading, ELF identification, and RW-load counting.

## Important APIs/data structures

- `ML_(is_elf_object_file)` checks an in-memory byte prefix for ELF identity and optionally permits relocatable files with `rel_ok`.
- `ML_(read_elf_object)` reads ELF object-level information for a `DebugInfo`: sections, symbols, file/line metadata where immediately available, CFI roots, and associated object layout.
- `ML_(read_elf_debug)` loads `.debug_*` sections and separate debuginfo files after `ML_(read_elf_object)`, supporting lazy debug loading.
- `ML_(check_elf_and_get_rw_loads)` validates an ELF file descriptor and counts read-write load segments, optionally using a segment-counting mode.
- `DebugInfo` is the mutable destination and source of filename/mapping state.

## Control flow

The expected sequence is object notification creates or updates a `DebugInfo`; `ML_(read_elf_object)` reads the main ELF enough to populate mappings, symbols, and immediate unwind metadata; later `ML_(read_elf_debug)` pulls full `.debug_*` sections and separate debuginfo when needed. The RW-load checker participates earlier in mapping-observation logic to decide when an object has enough mappings to load.

## Dependencies

The header includes `pub_core_basics.h` for `SizeT` and related types and `pub_core_debuginfo.h` for `DebugInfo`. Implementations integrate with image access, DWARF readers, EXIDX on ARM, storage canonicalization, and debuginfo file-discovery logic.

## Integration points

ELF loading is the principal source of `DiSlice`s passed to `priv_readdwarf.h`, `priv_readdwarf3.h`, and `priv_readexidx.h`. Its output lands in `priv_storage.h` tables, including symbols, source locations, CFI, EXIDX-derived CFI, soname, section address/bias fields, and debug/primary object bias pairs.

## Risks

- `read_elf_object` must precede `read_elf_debug`; lazy loading depends on that contract.
- Primary-object and separate-debug-object biases differ, and choosing the wrong bias corrupts source locations or CFI ranges.
- ELF objects can have unusual segment layouts, multiple RW segments, compressed sections, build-id/debuglink references, and missing or partial debug sections.
- Counting RW loads incorrectly can delay or prematurely trigger debuginfo reads.

## Test/build signals

Signals include successful symbolication and stack unwinding for executables, shared libraries, PIEs, prelinked or separated debuginfo files, compressed DWARF sections, and binaries with multiple load segments. Lazy-loading tests should verify that `.debug_*` sections are deferred until required and then populate the same `DebugInfo` correctly.
