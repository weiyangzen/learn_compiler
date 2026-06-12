# Research: sources/yasm/libyasm/listfmt.h

## Purpose

`listfmt.h` declares the pluggable listing-format interface used to produce assembler listing files from an object, architecture, and line map.

## Important APIs/Data Structures

`yasm_listfmt_base` must be the first field of every concrete listing format and stores the selected `yasm_listfmt_module`. The module contains `name`, `keyword`, and function pointers for `create`, `destroy`, and `output`. Inline macros expose `yasm_listfmt_keyword()`, `yasm_listfmt_create()`, `yasm_listfmt_destroy()`, and `yasm_listfmt_output()`.

## Control Flow

The driver loads a list-format module, creates its instance with input and object filenames, emits output through the module callback, and destroys the instance through the base-module pointer.

## Dependencies

The header references `FILE`, `yasm_linemap`, `yasm_arch`, and `yasm_listfmt` types supplied by surrounding libyasm headers. It uses macro dispatch unless `YASM_DOXYGEN` is defined.

## Integration Points

Listing modules are loaded through the module registry and consume line-map/source information during output. The interface is selected by keyword on the command line or build configuration.

## Risks

Concrete implementations must place `yasm_listfmt_base` first; otherwise macro casts invoke the wrong module table. The create function may return NULL, and callers must handle unavailable listing support.

## Test and Build Signals

Signals include list-format modules compiling against this ABI, successful module lookup by keyword, and listing output that correlates bytecode and source lines through `yasm_linemap`.
