# Research: sources/valgrind/coregrind/m_mach/priv_dyld_internals.h

## Purpose

`priv_dyld_internals.h` defines private Darwin dyld shared-cache constants and metadata structures used by Valgrind's dyld-cache loader. It mirrors selected Apple dyld shared-cache layout declarations inside the Valgrind source tree.

## Important APIs and Data Structures

- Cache magic constants identify supported cache architectures: x86_64, x86_64 Haswell, arm64, and arm64e.
- `dyld_cache_header` describes the shared cache header, including mappings, image text table offsets, UUIDs, format flags, subcache metadata, Rosetta regions, image arrays, Objective-C options, cache atlas, and dynamic data.
- `dyld_cache_mapping_info` describes mapped cache regions with address, size, file offset, and protections.
- `dyld_subcache_entry` and `dyld_subcache_entry_v1` describe newer and older subcache metadata.
- `dyld_cache_image_text_info` maps a cached image path to UUID, unslid text load address, text size, and path offset.

## Control Flow

This is a header-only structure definition file. Runtime interpretation happens in `dyld_cache.c`, which uses offsets and count fields to walk mappings, subcaches, and image text records.

## Dependencies

The declarations are enabled only for `VGO_darwin`. The header expects integer types and `uuid_t` to be available through prior includes in consuming C files.

## Integration Points

`dyld_cache.c` includes this header to validate cache magic, compute runtime addresses, notify mmap tracking, and locate cached dylib text segments for debuginfo loading.

## Risks

The structures copy private Apple layout details, so they can become stale when dyld changes the shared-cache format. Bitfield layout and integer widths must match the compiler and target ABI. Consumers use offset comparisons as compatibility gates, so new fields must be appended carefully.

## Test and Build Signals

Signals include successful Darwin builds with current SDK headers and runtime dyld-cache parsing on macOS 11+ for both x86_64 and arm64 caches. Debug logs from `dyld_cache.c` should print coherent header, mapping, subcache, and image text values.
