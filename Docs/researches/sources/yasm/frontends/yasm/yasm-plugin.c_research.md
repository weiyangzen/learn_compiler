# Research: sources/yasm/frontends/yasm/yasm-plugin.c

## Purpose
`yasm-plugin.c` implements a small cross-platform dynamic plugin loader for shared-library CMake builds. It loads plugin libraries, finds `yasm_init_plugin`, invokes it, and tracks handles for later unloading.

## Important APIs/Data Structures
Public functions are `load_plugin(const char *name)` and `unload_plugins(void)`. Internal state is `loaded_plugins`, a dynamically resized `void **` array, and `num_loaded_plugins`. The helper `load_dll` abstracts `LoadLibrary` on Windows and `dlopen(..., RTLD_NOW)` on GCC/Unix-like builds.

## Control Flow
`load_plugin` constructs platform-specific candidate filenames (`name.dll`, `lib{name}.so`, `{name}.so`, then raw `name`), tries to load one, records the handle, locates `yasm_init_plugin` with `GetProcAddress` or `dlsym`, and calls it. `unload_plugins` iterates recorded handles and closes each with `FreeLibrary` or `dlclose`, then frees the handle array.

## Dependencies
It depends on `util.h`, `string.h`, `libyasm-stdint.h`, `yasm-plugin.h`, and platform dynamic loading headers: `windows.h` or `dlfcn.h`.

## Integration Points
`yasm.c`, `tasm.c`, and `vsyasm.c` call `load_plugin("yasmstd")` in CMake shared builds and expose `-N/--plugin` where enabled. Plugin initialization registers architecture/parser/object-format modules with libyasm.

## Risks
If the library loads but `yasm_init_plugin` is missing, the function returns failure but leaves the handle stored for later unload. Search paths rely on the platform dynamic loader, so build-tree/runtime library path setup matters. There is no duplicate-load detection.

## Test/Build Signals
Shared CMake builds should successfully load `yasmstd`; `yasm --help` should list registered modules. Tests should cover missing plugin names, raw path loading, duplicate plugin options, and unload on normal cleanup.
