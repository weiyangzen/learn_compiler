# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/ccs.h

## Purpose
`ccs.h` defines the shared CCS table contract for Newlib iconv. It names invalid-table markers, optimization and storage modes, binary external-table layout offsets, and the descriptor structures used to represent both built-in and selected runtime CCS conversion tables.

## Important APIs/data structures
The header exposes several constants that other iconv CCS code depends on:

- `INVALC`, `INVBLK`, and `LOST_C` mark invalid codes, empty speed-table blocks, and lossy reverse mappings.
- `TABLE_VERSION_1`, `TABLE_8BIT`, `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, `TABLE_SPEED_OPTIMIZED`, `TABLE_BUILTIN`, and `TABLE_EXTERNAL` classify table format, width, optimization strategy, and storage source.
- `EXTTABLE_*` offsets describe the serialized external `.cct` binary header, including version, bit width, CCS name length, name location, and endian-specific offsets and lengths for from-UCS and to-UCS speed/size tables.
- `RANGES_NUM_INDEX`, `UNRANGED_NUM_INDEX`, `FIRST_UNRANGED_INDEX_INDEX`, and `FIRST_RANGE_INDEX` describe the initial fields in size-optimized table data.
- `iconv_ccs_t` describes a built-in CCS table: version, name, bit width, from-UCS optimization type and pointer, and to-UCS optimization type and pointer.
- `iconv_ccs_desc_t` describes a selected table instance: bit width, built-in versus external type, optimization type, and pointer to table data.
- `_iconv_ccs[]` is declared as the null-terminated global array of enabled built-in CCS descriptors.

## Control flow
The file has compile-time control flow only. If `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__` is defined, it defines `TABLE_USE_SIZE_OPTIMIZATION`, selecting size-optimized table preference for code that includes this header. It also maps endian-neutral external-table offset names to little-endian or big-endian fields according to `BYTE_ORDER`. Runtime code then uses these constants and structures to select the correct conversion table representation.

## Dependencies
`ccs.h` includes `<_ansi.h>`, `<sys/types.h>`, and `<sys/param.h>` for Newlib attributes, fixed-width integer typedefs such as `__uint16_t`, and `BYTE_ORDER`/endianness macros. `LOST_C` depends on `DEFAULT_CHARACTER` being available from surrounding iconv headers or build context. The externally declared `_iconv_ccs[]` is defined by `ccsbi.c` when built-in CCS support is enabled.

## Integration points
This header is the core ABI between generated CCS table sources, the built-in registry in `ccsbi.c`, the feature-selection declarations in `ccsbi.h`, and any runtime code that opens external `.cct` files. The external table constants must match the binary assets listed by `binary/Makefile.inc`. The descriptor layout is also the contract used by generated per-encoding table definitions that export `const iconv_ccs_t` objects.

## Risks
Changing offsets, marker values, or structure layout can break compatibility with generated tables and external `.cct` files. The endian-dependent offset aliases are only defined for recognized `BYTE_ORDER` values; a missing or unusual platform definition can leave required `EXTTABLE_*_OFF` aliases undefined. Optimization-selection macros can alter which tables are referenced, so mismatches between generated table availability and compile-time preferences may produce link or runtime lookup failures.

## Test/build signals
Compile signals include successful inclusion by `ccsbi.h`, generated table sources, and runtime iconv code without missing typedefs or endian macros. Link signals include a resolved `_iconv_ccs` definition from `ccsbi.c` and compatible `iconv_ccs_t` objects from enabled table sources. Runtime signals include successful conversions through both speed- and size-optimized mappings and, for external tables, correct parsing of `.cct` headers using the offsets defined here.
