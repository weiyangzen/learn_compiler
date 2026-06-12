# Research: sources/yasm/libyasm/module.h

## Purpose

`module.h` declares the registry interface for loading, listing, and registering Yasm module implementations.

## Important APIs/Data Structures

`yasm_module_type` enumerates architecture, debug format, object format, list format, parser, and preprocessor modules. `yasm_load_module()`, `yasm_list_modules()`, and `yasm_register_module()` are the generic calls; convenience macros specialize them for each module class.

## Control Flow

Callers load a module by type and keyword, list available modules with a reporting callback, or register module data under a keyword during static or dynamic initialization.

## Dependencies

The header only depends on `YASM_LIB_DECL` and shared type visibility. Concrete modules provide the data pointers returned by the registry.

## Integration Points

This is the selection layer connecting command-line keywords to `arch`, `dbgfmt`, `objfmt`, `listfmt`, `parser`, and `preproc` module structs.

## Risks

The API returns `void *`, so callers must cast according to the requested `yasm_module_type`. Keyword collisions or registering data with the wrong type can fail later through invalid module-table casts.

## Test and Build Signals

Signals include successful lookup of known keywords, correct listing output, and end-to-end assembly with selected parser/preprocessor/object/debug/list modules.
