# Research: sources/valgrind/memcheck/mc_main_asm.c

## Purpose

This file provides non-generic assembly implementations of selected Memcheck load-validity helpers that otherwise live in `mc_main.c`. The file comment states that keeping these helpers separate avoids undefined references at link time when compiling with LTO, and may also allow toolchain-specific LTO handling.

The implemented helpers are fast paths for little-endian 64-bit and 32-bit validity loads:

- `vgMemCheck_helperc_LOADV64le`
- `vgMemCheck_helperc_LOADV32le`

They are emitted only when `ENABLE_ASSEMBLY_HELPERS`, `PERF_FAST_LOADV`, and a supported platform macro are present. Unsupported platforms fall back to generic implementations in `mc_main.c`.

## Important APIs And Data Structures

- `vgMemCheck_helperc_LOADV64le`: assembly helper that returns validity bits for a 64-bit little-endian load.
- `vgMemCheck_helperc_LOADV32le`: assembly helper that returns validity bits for a 32-bit little-endian load.
- `primary_map`: global shadow-memory primary map referenced directly from assembly.
- `mc_LOADVn_slow`: slow helper used when the assembly fast path cannot prove the entire access is either fully defined or fully undefined.
- Shadow byte encodings embedded in the assembly:
  - `0xAAAA` is treated as `VA_BITS16_DEFINED`.
  - `0x5555` is treated as `VA_BITS16_UNDEFINED`.
  - `0xAA` is treated as `VA_BITS8_DEFINED`.
  - `0x55` is treated as `VA_BITS8_UNDEFINED`.
  - `0x0` is returned for `V_BITS32_DEFINED`.
  - `0xFFFFFFFF` is returned for `V_BITS32_UNDEFINED`.

The file includes `pub_tool_basics.h`, `pub_tool_poolalloc.h`, `pub_tool_hashtable.h`, `pub_tool_tooliface.h`, and `mc_include.h` to make the helper declarations and global symbols visible to the compiler and assembler integration.

## Control Flow

For each helper, the assembly first checks alignment. `LOADV64le` requires 8-byte alignment, while `LOADV32le` requires 4-byte alignment. Misaligned addresses immediately branch to the slow helper.

On the fast path, the helper indexes `primary_map` using the high address bits, then uses low address bits to locate the relevant shadow byte or halfword. If the shadow pattern shows that the whole access is defined, the helper returns zero validity bits. If the shadow pattern shows that the whole access is undefined, it returns all bits set. Any mixed or unusual pattern falls back to `mc_LOADVn_slow`.

The ARM variants call `mc_LOADVn_slow` with `bl` after saving registers and then return through `pop`. The x86 variants tail-call `mc_LOADVn_slow` after placing arguments in registers. The assembly defines symbol size metadata and switches back with `.previous`.

## Dependencies

The code depends on platform preprocessor macros to select the correct assembly dialect:

- ARM Linux: `VGP_arm_linux`
- x86 Linux, Solaris, or FreeBSD for `LOADV64le`
- x86 Linux or Solaris for `LOADV32le`

It also depends on the ABI conventions implied by each assembly block. The helpers assume specific argument and return registers, direct symbol access to `primary_map`, and compatible linkage for `mc_LOADVn_slow`.

## Integration Points

These functions integrate with Memcheck's generated or helper-call load-validity checking path. The generic implementation is intentionally outside this file; this file only supplies optimized platform-specific symbols when enabled.

The fast helpers integrate with shadow-memory state through `primary_map`. The slow fallback integrates with the shared C implementation through `mc_LOADVn_slow(a, nbits, 0)`, where `nbits` is `64` or `32`.

## Risks

- The assembly embeds shadow-state constants directly. If the C-side encodings change, these helpers must be updated in lockstep.
- ABI assumptions are explicit and fragile. Register use, symbol visibility, and object format directives differ between ARM and x86 variants.
- The file only covers little-endian helpers and selected platforms. Misconfigured platform macros could silently use a generic path or fail to define an expected optimized symbol.
- The LTO note indicates a build/link sensitivity. Moving these helpers back into another translation unit could reintroduce undefined references under LTO.
- Fast path correctness relies on exact alignment checks and shadow-map indexing. Off-by-one shifts or wrong scale factors would cause false definedness results.

## Test And Build Signals

Build signals in the file are dominated by preprocessor selection. A build with `ENABLE_ASSEMBLY_HELPERS` and `PERF_FAST_LOADV` on supported targets should emit global symbols for the helper names. Other builds should rely on the generic implementation in `mc_main.c`.

Runtime validation should exercise aligned and misaligned 32-bit and 64-bit little-endian loads with fully defined, fully undefined, and mixed shadow states. The mixed and misaligned cases are especially important because they verify the fallback to `mc_LOADVn_slow`.
