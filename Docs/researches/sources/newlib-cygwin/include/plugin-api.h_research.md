# Research: sources/newlib-cygwin/include/plugin-api.h

## Purpose
Defines the external linker plugin ABI used by GNU linkers and LTO-style plugins. It specifies status codes, symbol models, file handles, section access callbacks, transfer-vector tags, and the plugin `onload` entry point.

## Important APIs/Data Structures
Core types include `ld_plugin_input_file`, `ld_plugin_symbol`, `ld_plugin_section`, and `ld_plugin_tv`. Enums define status, output type, symbol kind/visibility/resolution, message level, and transfer-vector tags. Function typedefs model claim-file, all-symbols-read, cleanup, symbol, file, section, ordering, and unique-segment callbacks.

## Control Flow
The linker loads a plugin and calls `ld_plugin_onload` with a transfer vector. The plugin records callbacks, registers handlers, claims files in `claim_file`, adds symbols, later receives resolution data, and may add generated files or request section ordering before cleanup.

## Dependencies
Requires a 64-bit unsigned integer type from `stdint.h`, `inttypes.h`, or prior configuration and includes `sys/types.h` for `off_t`. C++ consumers receive `extern "C"` linkage.

## Integration Points
Used between `ld`/`gold` and compiler plugins such as LTO. Section APIs are explicitly constrained to claim-file time, while `update_section_order` is for all-symbols-read time.

## Risks
Callback timing is part of the ABI; calling section accessors outside the claim-file handler can be invalid. Transfer-vector tag additions must remain ABI-compatible. Some callbacks allocate memory that the plugin must free.

## Test/Build Signals
Builds should compile plugins against this header and link against a linker exposing matching transfer-vector tags. Integration tests should claim IR files, add symbols, resolve symbols, add generated objects, and exercise section-order/unique-segment paths.
