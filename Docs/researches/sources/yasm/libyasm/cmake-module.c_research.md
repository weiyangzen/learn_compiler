# Research: sources/yasm/libyasm/cmake-module.c

## Purpose

`cmake-module.c` implements a static module registry used by CMake-generated YASM builds. Instead of dynamically loading modules, it stores registered module descriptors in per-type hash-array mapped tries and provides lookup/listing APIs.

## Important APIs and Data Structures

- `loaded_module` is a local struct documenting keyword/data pairs, though the HAMT stores keyword and data directly.
- `loaded_modules[]` is a six-entry static array of `HAMT *`, one per `yasm_module_type`.
- `yasm_register_module()` creates the HAMT for a module type if needed and inserts or replaces a keyword mapping.
- `yasm_load_module()` looks up a module descriptor by type and keyword.
- `yasm_list_modules()` traverses all registered modules for one type.
- `yasm_list_one_module()` casts each descriptor to the module struct matching the requested type and calls a user-supplied print callback with its name and keyword.

## Control Flow

Registration receives a module type, keyword, and descriptor pointer. It asserts the type is within the static array, creates a HAMT with YASM's internal error callback if needed, and inserts the mapping with replacement enabled. Lookup checks whether the type has a registry and then performs `HAMT_search()`. Listing builds a small context object and traverses the relevant HAMT, switching on module type to interpret each descriptor as `yasm_arch_module`, `yasm_dbgfmt_module`, `yasm_objfmt_module`, `yasm_listfmt_module`, `yasm_parser_module`, or `yasm_preproc_module`.

## Dependencies

This file includes `<util.h>` and `<libyasm.h>`, which provide assertions, HAMT APIs, module type definitions, module descriptor structs, and `yasm_internal_error_`.

## Integration Points

The registry backs public module loading/listing APIs in builds where modules are linked statically. Module initialization code calls `yasm_register_module()`, user selection paths call `yasm_load_module()`, and CLI/help paths call `yasm_list_modules()` to enumerate available architectures, object formats, debug formats, list formats, parsers, and preprocessors.

## Risks

The array has a hard-coded size of six and assumes `yasm_module_type` values are dense and below that count. The assertion compares `type < sizeof(loaded_modules)`, which is byte count rather than element count; this is loose on typical platforms and could miss invalid type values. Registered module data is not owned or freed by the HAMT destroy callback. There is no synchronization around the global registry, so registration and lookup are not thread-safe.

## Test and Build Signals

Signals include static CMake builds listing all expected modules, selecting modules by keyword, replacing a duplicate keyword without freeing static descriptors, and failing gracefully for unknown keywords. A focused test should also catch out-of-range module types and validate `yasm_list_modules()` for every `YASM_MODULE_*` case.
