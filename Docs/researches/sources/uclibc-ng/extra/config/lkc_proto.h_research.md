# Research: sources/uclibc-ng/extra/config/lkc_proto.h

## Purpose
`lkc_proto.h` is a prototype list for core Kconfig functions. It is intentionally included through a `P` macro wrapper in `lkc.h`, allowing compact declarations without repeating `extern` syntax.

## Important APIs/Data Structures
The file declares configuration APIs such as `conf_parse`, `conf_read`, `conf_write`, `conf_write_autoconf`, `change tracking`, `and message callbacks. It declares the global rootmenu`, `menu query/help functions`, `symbol_hash`, `symbol lookup/search/value APIs`, `property naming`, `and expr_print`.

## Control Flow
There is no executable control flow. Inclusion works by requiring the includer to define `P(name,type,arg)` before including this file. Each line then expands into a function or object declaration.

## Dependencies
The declarations depend on types from `expr.h and lkc.h: struct menu`, `struct symbol`, `struct property`, `struct expr`, `struct gstr`, `struct list_head`, `enum symbol_type`, `enum prop_type`, `and tristate`.

## Integration Points
The front ends use these declarations for all core interactions: parsing Kconfig files, reading `.config`, writing results, searching symbols, printing expression help, and querying menu visibility.

## Risks
This file is fragile outside its intended include context because `P` must be defined. Signature drift between definitions and this prototype list would break all front-end builds. It also exposes global objects such as `rootmenu` and `symbol_hash`, so consumers can accidentally depend on internals.

## Test/Build Signals
Compiler diagnostics are the main signal. Any mismatch is likely to surface when building `mconf`, `nconf`, `qconf`, or shared Kconfig object files.
