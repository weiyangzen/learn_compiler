# Research: sources/pkg-config/glib/glib/valgrind.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/pkg-config/glib/glib/valgrind.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/pkg-config/glib/glib/valgrind.h/chunk-20b833c49d14-00001-of-00002_research.md` |
| 2 | 262144-282946 | `Docs/researches/chunks/sources/pkg-config/glib/glib/valgrind.h/chunk-20b833c49d14-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-20b833c49d14-00001-of-00002`

## `sources/pkg-config/glib/glib/valgrind.h`

This chunk is the beginning and large middle of Valgrind’s public client-request header, vendored under GLib’s pkg-config sources. It is a standalone C header intended for inclusion by application/client code so programs can issue Valgrind requests, define wrappers/replacements, and still run normally outside Valgrind. The file has its own BSD-style license and explicitly differs from the GPL licensing of most Valgrind sources.

Important configuration includes the include guard `__VALGRIND_H`, version macros `__VALGRIND_MAJOR__ 3` and `__VALGRIND_MINOR__ 8`, and platform detection macros such as `PLAT_x86_linux`, `PLAT_amd64_linux`, `PLAT_arm_linux`, `PLAT_s390x_linux`, and `PLAT_mips32_linux`. Unsupported targets automatically define `NVALGRIND`, which compiles client requests down to their default values rather than emitting Valgrind-recognized instruction sequences.

The central client-request API is macro-based: `VALGRIND_DO_CLIENT_REQUEST`, `VALGRIND_DO_CLIENT_REQUEST_STMT`, and `VALGRIND_DO_CLIENT_REQUEST_EXPR`. When `NVALGRIND` is not set, these expand to architecture-specific inline assembly “magic” instruction sequences that Valgrind’s JIT recognizes. Each supported architecture defines an `OrigFn` type and support macros such as `VALGRIND_GET_NR_CONTEXT`, `VALGRIND_CALL_NOREDIR_EAX`, `VALGRIND_CALL_NOREDIR_RAX`, `VALGRIND_BRANCH_AND_LINK_TO_NOREDIR_R11`, `VALGRIND_BRANCH_AND_LINK_TO_NOREDIR_R4`, `VALGRIND_CALL_NOREDIR_R1`, or `VALGRIND_CALL_NOREDIR_T9`.

The function wrapping layer provides wrapper/replacement symbol construction macros: `I_WRAP_SONAME_FNNAME_ZU`, `I_WRAP_SONAME_FNNAME_ZZ`, `I_REPLACE_SONAME_FNNAME_ZU`, and `I_REPLACE_SONAME_FNNAME_ZZ`. `VALGRIND_GET_ORIG_FN` maps to the architecture-specific original-function context retrieval. The many `CALL_FN_*` macros implement ABI-specific calls to original functions while preventing Valgrind redirection, covering void and word-returning functions with up to 12 word-sized arguments in the visible chunk.

Dependencies are intentionally minimal: only `<stdarg.h>` is included in this chunk, and the header relies heavily on compiler predefined macros, GCC statement expressions, `__asm__ volatile`, MSVC inline assembly for x86 Win32, and ABI-specific register/stack conventions. The code is sensitive to compiler mode, noting compatibility with `-ansi` and avoiding plain `asm` and C++-style comments.

Integration role is low-level and ABI-facing. Client code can compile these macros into normal binaries; under Valgrind, the JIT intercepts the special instruction preambles and performs requests or no-redirection calls. Outside Valgrind, request expressions return the supplied default value, and wrapper call sequences execute as ordinary indirect calls where applicable.

Risks are concentrated around architecture and compiler ABI correctness. The inline assembly manipulates stack alignment, caller-saved registers, red zones, DWARF CFI state, TOC pointers on PPC64, and saved registers such as `$gp`/`$ra` on MIPS. Small changes can break unwinding, argument passing, stack alignment, or Valgrind’s ability to recognize the magic sequences. The header also uses non-standard compiler extensions such as GCC statement expressions and `__typeof__`, so portability depends on the selected platform blocks.

Study notes: read this as an ABI contract, not normal application code. The repeated `CALL_FN_W_*` definitions encode each target calling convention explicitly: x86 pushes stack args, amd64 uses `rdi/rsi/rdx/rcx/r8/r9` plus stack args and red-zone avoidance, PPC uses `r3-r10`, ARM uses `r0-r3`, s390x uses `r2-r6`, and MIPS uses `$a0-$a3` plus stack slots. The chunk ends just as the architecture-independent public request-code section begins, at an `ABIWARNING` comment before the visible enum contents.

### Chunk 2: `chunk-20b833c49d14-00002-of-00002`

## `sources/pkg-config/glib/glib/valgrind.h`

This chunk defines the public client-request surface for Valgrind annotations: request IDs, convenience macros, and printf-style helper functions that let client code communicate with Valgrind tools at runtime.

Important symbols include `Vg_ClientRequest`, whose enum values are ABI-like request codes. The comment explicitly warns not to reorder or delete entries, implying compatibility with Valgrind/tool decoding. Exposed macros cover runtime detection (`RUNNING_ON_VALGRIND`), translation invalidation (`VALGRIND_DISCARD_TRANSLATIONS`), Valgrind logging (`VALGRIND_PRINTF`, `VALGRIND_PRINTF_BACKTRACE`), non-simulated calls, error counting, custom allocator annotations, memory pools, stack registration, Wine PDB debug-info loading, IP-to-source mapping, and per-thread error reporting suppression.

The implementation depends on lower-level macros not visible in this chunk: `VALGRIND_DO_CLIENT_REQUEST_EXPR` and `VALGRIND_DO_CLIENT_REQUEST_STMT`. It also relies on C varargs support (`va_list`, `va_start`, `va_end`) and platform/compiler conditionals for GCC/Intel attributes, MSVC `__inline`, `uintptr_t`, and `NVALGRIND` behavior. When `NVALGRIND` is defined, the printf helpers compile to no-op returns.

Its integration role is to let GLib or downstream C/C++ code annotate behavior for Valgrind without linking to Valgrind libraries. This is especially relevant for custom allocators, memory pools, alternate stacks, JIT/self-modifying code, and tests that need Valgrind error counts.

Risks are mostly ABI and portability risks. Request numeric values must remain stable. Pointer/integer casts use `unsigned long` outside MSVC, which assumes pointer-sized `unsigned long` on supported non-MSVC platforms. The non-simulated call macros are explicitly fragile: called functions should avoid libc, globals, dynamic linking interactions, and side effects that may crash under Valgrind. Error reporting disablement behaves like a per-thread stack and must be balanced with re-enablement.

Study notes: focus on the allocator APIs first: `VALGRIND_MALLOCLIKE_BLOCK`, `VALGRIND_RESIZEINPLACE_BLOCK`, `VALGRIND_FREELIKE_BLOCK`, and the `VALGRIND_MEMPOOL_*` family. They explain how Valgrind tools recover heap semantics for nonstandard allocators. Also note that `VALGRIND_PRINTF*` uses by-reference `va_list` request variants because older by-value variants are documented as unsafe on many ABIs.
