# Research: sources/make/src/load.c

## Purpose
`load.c` implements GNU Make's `load` directive support for dynamic objects. It opens shared libraries, finds setup and unload symbols, verifies GPL compatibility, invokes module setup, records loaded modules, updates `.LOADED`, and unloads modules when requested or at shutdown.

## Important APIs and Data Structures
The main public functions are `load_file(const floc *flocp, struct file *file, int noerror)`, `unload_file(const char *name)`, and `unload_all()`. Internal `load_object()` returns a setup function pointer.

`setup_func_t` is a pointer to `int (*)(unsigned int abi, const floc *flocp)`. `unload_func_t` is a pointer to `void (*)(void)`. `struct load_list` tracks loaded object name, `dlopen()` handle, unload callback, and next pointer. `loaded_syms` is the module list.

The setup and unload suffixes are `_gmk_setup` and `_gmk_unload`; the GPL marker symbol is `plugin_is_GPL_compatible`.

## Control Flow
When `MAKE_LOAD` is enabled, `load_file()` parses names of the form `object(symbol)` to split the object path and explicit setup symbol. It interns the object name, skips already-loaded files by returning `-1`, calls `load_object()`, and invokes the setup function with `GMK_ABI_VERSION`. A nonzero setup result appends the object name to `.LOADED`.

`load_object()` opens the global symbol table once with `dlopen(NULL, RTLD_NOW|RTLD_GLOBAL)`, derives a default setup symbol from the basename prefix when none was supplied, first searches global symbols, then `dlopen()`s the requested object from `./` or the platform search path. It verifies the GPL marker, resolves setup, records the object handle, derives and stores an optional unload function, and returns setup.

`unload_file()` finds a matching loaded object, calls its unload hook if present, closes the handle, unlinks the list entry, and frees it. `unload_all()` drains the list. When `MAKE_LOAD` is disabled, `load_file()` reports unsupported-platform failure unless `noerror` is set, `unload_file()` is fatal, and `unload_all()` is a no-op.

## Dependencies
The enabled path depends on `makeint.h`, `string.h`, `ctype.h`, `stdlib.h`, `dlfcn.h`, `errno.h`, `debug.h`, `filedef.h`, and `variable.h`. It uses `dlopen`, `dlsym`, `dlclose`, `dlerror`, Make allocation/string-cache helpers, diagnostics, debug logging, file database lookup, and variable definition APIs.

## Integration Points
Makefile `load` directives produce `struct file` inputs to `load_file()`. Loaded objects are expected to include `gnumake.h` and expose setup/unload symbols. `loadapi.c` provides the API those modules call after setup. The `.LOADED` variable records successful loads for makefile visibility.

## Risks
Dynamic loading is platform-sensitive and security-sensitive because loaded code runs in-process. The default symbol derivation copies only alphanumeric and underscore basename characters before appending `_gmk_setup` or `_gmk_unload`; unusual filenames may derive surprising symbols. `new->name` stores the interned load name, so all future unloads must use the same canonical string. `dlopen()` handles can remain loaded if fatal errors occur after opening but before list registration. The global-symbol-table first lookup lets already-loaded symbols satisfy a load request without opening the object.

## Test and Build Signals
Tests should cover explicit and derived setup symbols, already-loaded behavior, `noerror`, missing object, missing GPL marker, missing setup symbol, optional unload hook, `.LOADED` updates, `unload_file()`, `unload_all()`, and disabled `MAKE_LOAD` builds.
