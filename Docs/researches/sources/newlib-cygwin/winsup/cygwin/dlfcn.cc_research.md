# Research: sources/newlib-cygwin/winsup/cygwin/dlfcn.cc

## Purpose

`dlfcn.cc` implements POSIX dynamic loading APIs for Cygwin by translating `dlopen`, `dlsym`, `dlclose`, `dlerror`, and `dladdr` into Windows module-loader calls plus Cygwin DLL bookkeeping. It reconciles Unix library naming conventions (`libfoo.so`) with Cygwin/Windows naming (`cygfoo.dll`, `foo.dll`), searches Cygwin-style paths, and maintains Cygwin's internal `dlls` list for reference counts and fork behavior.

## Important APIs/Data Structures

- Exported C APIs: `dlopen`, `dlsym`, `dlclose`, `dlerror`, and `dladdr`.
- `tmp_pathbuf_allocator` adapts `tmp_pathbuf` storage to the `allocator_interface` expected by `pathfinder`.
- `pathfinder::basenamelist` stores candidate library basenames.
- `path_conv` resolves a POSIX candidate into a native Windows path.
- `_my_tls.locals.dl_buffer` and `_my_tls.locals.dl_error` implement thread-local `dlerror` state.
- `dlls`, `dll`, and `DLL_NATIVE`/loaded DLL records connect dynamic loading to `dll_init.cc`.

## Control Flow

`dlopen` first handles `NULL` or empty names by returning the main module handle. For named loads, it determines whether the input includes a directory, builds basename candidates, and constructs a `pathfinder`. Names without a directory search `LD_LIBRARY_PATH`, `/usr/bin`, and `/usr/lib`; names with a directory search that directory and may also map an executable-adjacent `/lib` reference to `/bin`.

After filesystem search, `dlopen` falls back to a relative `path_conv` so the Windows loader can apply its normal DLL search path. The resolved wide path gets a trailing dot if its final component has no dot, preventing Windows from implicitly adding `.dll` where POSIX requested an exact suffixless name. `RTLD_NOLOAD` uses `GetModuleHandleExW`; otherwise `LoadLibraryW` loads the module. On success, Cygwin DLL records are found or created, reference counts are updated, native DLLs are registered as `DLL_NATIVE`, and `RTLD_NODELETE` pins the module.

`dlsym` uses `GetProcAddress` on a specific handle. With `RTLD_DEFAULT`, it enumerates process modules via `EnumProcessModules` and returns the first matching symbol. `dlclose` decrements Cygwin's reference count, detaches native DLL records when their count reaches zero, and calls `FreeLibrary` unless the DLL is pinned. `dladdr` finds a module from an address, fills module base and POSIX filename, and intentionally does not resolve nearest symbol names.

## Dependencies

- Windows loader and process APIs: `LoadLibraryW`, `FreeLibrary`, `GetModuleHandle`, `GetModuleHandleExW`, `GetProcAddress`, `GetModuleFileNameW`, `EnumProcessModules`.
- Cygwin path machinery: `pathfinder`, `path_conv`, `cygwin_conv_path`, `mount_table`.
- Cygwin DLL registry: `dll_init.h`, global `dlls`, `dlls.find`, `dlls.alloc`, `dlls.detach`.
- TLS: `cygtls.h` for `dlerror` storage.
- `global_progname` and `get_exedir` for executable directory mapping.

## Integration Points

- Dynamic loads are integrated with fork recovery through `dlls.reload_on_fork` and `dll` records maintained in `dll_init.cc`.
- Search behavior intentionally differs from linked DLL loading: `dlopen` respects Cygwin path conversion and `LD_LIBRARY_PATH`; normal Windows-linked dependencies do not.
- `RTLD_NODELETE` uses Windows module pinning and Cygwin's `INT_MIN` count convention.
- `dladdr` gives consumers a POSIX path for a Windows module file, tying debugger/introspection APIs back to Cygwin path conversion.

## Risks

- `set_dl_error` ignores its string argument and stores `strerror(get_errno())`; callers get a generic errno-derived message rather than contextual text.
- `RTLD_DEFAULT` symbol search order is process module enumeration order, not ELF global-scope resolution.
- Symbol lookup uses Windows export names directly, so ELF-style symbol interposition/versioning semantics are not present.
- The temporary allocator is stack-scope-sensitive; comments warn it breaks if nested `tmp_pathbuf` users consume newer stack-frame chunks unexpectedly.
- `dladdr` does not populate `dli_sname` or `dli_saddr`, so consumers needing symbol-level data must handle nulls.

## Test/Build Signals

- Build signals include matching `pathfinder` allocator APIs, `dll_init` declarations, and PSAPI availability.
- Runtime tests should cover `dlopen(NULL)`, suffix mapping from `lib*.so` to `cyg*.dll`, explicit directory loads, no-directory search through `LD_LIBRARY_PATH`, `RTLD_NOLOAD`, `RTLD_NODELETE`, native DLL loads, repeated `dlopen`/`dlclose`, and `dlerror` clearing behavior.
- `dladdr` tests should verify address-to-module conversion and POSIX path output, while expecting no symbol name.
