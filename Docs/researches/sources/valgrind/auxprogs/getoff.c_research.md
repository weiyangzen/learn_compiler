# Research: sources/valgrind/auxprogs/getoff.c

## Purpose
`getoff.c` builds host helper executables named `getoff-<platform>`. Valgrind gdbserver launches them to compute userspace ABI offsets that are difficult for the core to derive directly, currently the `lm_modid` offset in the dynamic linker's `struct link_map` for `QGetTlsAddr`.

## Important APIs/Data Structures
- `is_opt()` handles exact and prefix-style option matching.
- `usage()` documents `--help`, `-h`, `-v`, and `-o`.
- `main()` parses options, opens the output stream, and conditionally computes offsets.
- `HAVE_DLINFO_RTLD_DI_TLS_MODID` gates use of `<link.h>`, `<dlfcn.h>`, `dlinfo()`, and `RTLD_DI_TLS_MODID`.
- The `dummy_link_map` array is a probe buffer used to infer which word `dlinfo()` reads as the TLS module ID.

## Control Flow
The program defaults to stdout, optionally switches to an output file, and increments verbosity for `-v`. When `HAVE_DLINFO_RTLD_DI_TLS_MODID` is available, it fills a large word array with its indices, calls `dlinfo()` on that fake `link_map`, and prints `lm_modid_offset 0x...` as a byte offset. Errors increment `nr_errors`; unsupported builds produce no output unless verbose mode is enabled.

## Dependencies
It depends on generated `config.h`, GNU extensions via `_GNU_SOURCE`, libc I/O, and glibc-style `dlinfo(RTLD_DI_TLS_MODID)`. It only emits useful data on platforms where configure detected the needed API.

## Integration Points
The generated executable is launched automatically by Valgrind gdbserver when it receives the first `QGetTlsAddr` query. Its output format is a tiny key/value protocol consumed by core gdbserver support.

## Risks
- The offset calculation relies on the assumption that `dlinfo()` directly reads the `link_map` field from the supplied pointer.
- Platforms without the configure feature silently provide no offset unless `-v` is used.
- A failed output-file close can turn an otherwise successful probe into failure.
- The code computes only `lm_modid_offset`; related DTV offsets remain hardcoded elsewhere.

## Test/Build Signals
Build signals are successful compilation for each configured platform and presence or absence of `HAVE_DLINFO_RTLD_DI_TLS_MODID`. Runtime smoke tests are `getoff-<platform>`, `getoff-<platform> -v`, and `getoff-<platform> -o file`, verifying exit status and `lm_modid_offset` output on glibc systems.
