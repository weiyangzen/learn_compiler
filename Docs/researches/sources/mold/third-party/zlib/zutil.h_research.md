# Research: sources/mold/third-party/zlib/zutil.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zlib/zutil.h`
- **Purpose / symbols:** Internal zlib configuration header, not public API. Defines visibility (`ZLIB_INTERNAL`), local typedefs (`uch`, `ush`, `ulg`), `ERR_MSG`, `ERR_RETURN`, defaults like `DEF_WBITS` / `DEF_MEM_LEVEL`, memory helpers/macros (`zmemcpy`, `zmemcmp`, `zmemzero`), debug tracing macros, allocator prototypes, and `ZSWAP32`.
- **Dependencies / role / risks / notes:** Depends on public `zlib.h` plus libc headers when `STDC` and not `Z_SOLO`; also contains extensive platform detection (`OS_CODE`, `F_OPEN`, MSDOS/OS2/VMS/etc). It is the internal ABI/config nexus for the bundled zlib; compile-time macros here directly change codegen and exported behavior. Risk is macro-heavy portability logic and hidden coupling to build flags; study it before reading any other zlib `.c` file.
