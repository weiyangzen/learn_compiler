# Research: sources/uclibc-ng/utils/ldd.c

## Purpose
Implements a small uClibc `ldd` that reports dynamic library dependencies by either executing the target under trace mode or manually parsing ELF dynamic sections.

## Important APIs/Data Structures
- `MATCH_MACHINE`, `ELFCLASSM`, and `ELFDATAM` macros select compatible target architecture/class/endian.
- `struct library` is a linked list of dependency name, resolution state, and resolved path.
- Helpers locate ELF sections/program headers/dynamic tags, RPATH, interpreter, cache entries, and filesystem paths.
- Optional cache mapping uses ldso `header_t`/`libentry_t` and `LDSO_CACHE`.

## Control Flow
`main()` handles files and help, maps the cache, calls `find_dependencies()` for each input, recursively resolves unresolved libraries, prints `name => path`, then frees list nodes. `find_dependencies()` mmaps an ELF file, validates header/type, finds the interpreter, optionally tries runtime trace execution with `LD_TRACE_LOADED_OBJECTS=1`, and otherwise scans `DT_NEEDED` entries. `locate_library_file()` searches direct paths, RPATH, `LD_LIBRARY_PATH` when allowed, cache, interpreter directory, and default directories.

## Dependencies
Depends on `porting.h`, ELF definitions, byte-swap helpers, mmap/stat/file/process APIs, environment variables, and ldso cache/standalone feature macros.

## Integration Points
Built when shared support is enabled. Search behavior is intended to match uClibc loader paths. With `__LDSO_LDD_SUPPORT__`, it may execute the target or trusted loader for more accurate output.

## Risks
Running a target under ldd-style tracing is security-sensitive; the code constrains environment but still executes compatible binaries unless standalone loader mode is used. Manual ELF parsing assumes mapped offsets are valid and only lazily byte-swaps fields used. Memory cleanup frees library payloads but not every list node allocation. Cross-architecture support depends on compile-time macros.

## Test/Build Signals
Tests should cover static/non-ELF files, dynamic binaries, missing dependencies, RPATH and `LD_LIBRARY_PATH`, cache lookup, setuid detection, multiple input files, and architecture/class/endian mismatch handling.
