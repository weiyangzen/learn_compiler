# Research: sources/valgrind/coregrind/m_debuginfo/priv_misc.h

## Purpose

`priv_misc.h` collects small private debuginfo utilities that lack a more specific home: allocation wrappers for Valgrind's debuginfo arena, unaligned-safe primitive read/write helpers, and a small optional-`ULong` type.

## Important APIs/data structures

- `ML_(dinfo_zalloc)`, `ML_(dinfo_free)`, `ML_(dinfo_strdup)`, `ML_(dinfo_memdup)`, `ML_(dinfo_realloc)`, and `ML_(dinfo_shrink_block)` allocate and manage memory in `VG_AR_DINFO`. Allocation functions are documented as never returning `NULL`.
- `DEF_READ` generates functions such as `ML_(read_Int)`, `ML_(read_UInt)`, `ML_(read_Addr)`, and unaligned-safe external forms such as `ML_(readUAS_Int)`.
- `DEF_WRITE` generates functions such as `ML_(write_UShort)`, `ML_(write_UInt)`, `ML_(write_ULong)`, and `ML_(write_Addr)`, plus unaligned-safe variants.
- `ML_(read_UChar)` and `ML_(write_UChar)` handle single-byte access directly.
- `MaybeULong` stores a `ULong` plus a `Bool` validity flag.

## Control flow

At compile time, architecture macros choose direct unaligned loads/stores for x86 and amd64 and dispatch through UAS helpers on stricter-alignment architectures. Callers use the generated `ML_(read_*)` and `ML_(write_*)` functions without branching on alignment support. Memory allocation helpers centralize debuginfo lifetime and accounting.

## Dependencies

The file includes `pub_core_basics.h` for `SizeT`, integer aliases, and Valgrind architecture macros. The generated names rely on `VGAPPEND` and `vgModuleLocal` naming conventions. Implementations of allocation and UAS routines live outside this header.

## Integration points

`priv_image.h` includes this file for debuginfo allocation used by cursor string/memory duplication. `priv_tytypes.h` uses `MaybeULong` for type-size queries. Legacy or direct memory parsers, including disabled DWARF1 code in `readdwarf.c`, use `ML_(read_Int)`, `ML_(read_UShort)`, and related helpers.

## Risks

- Direct unaligned access is only enabled on x86/amd64; incorrect architecture detection would break strict-alignment targets.
- Read/write helpers use host endianness, so they are not suitable for cross-endian object parsing without additional conversion.
- Arena allocation never returns `NULL`, so callers are not structured for allocation failure recovery.
- UAS declarations must have matching definitions for every generated type on non-x86 architectures.

## Test/build signals

Builds across strict and relaxed alignment targets are the main signal. Runtime signals include successful parsing of unaligned binary structures and no alignment traps on ARM, s390x, MIPS, or RISC-V. Memory-tool self-tests should cover allocation/free paths and leak-free teardown of debuginfo data.
